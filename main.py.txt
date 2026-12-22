import io
import os
from kivy.app import App
from kivy.core.image import Image as CoreImage
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.button import Button
from kivy.uix.image import Image
from kivy.uix.label import Label
from kivy.uix.popup import Popup
from kivy.uix.filechooser import FileChooserIconView
from kivy.uix.scrollview import ScrollView
from kivy.utils import platform

import fitz  # PyMuPDF
from docx import Document


class DocumentViewerApp(App):
    def build(self):
        self.title = "PDF & DOCX Viewer"
        root = BoxLayout(orientation="vertical", padding=10, spacing=10)

        # Górny pasek
        top_bar = BoxLayout(size_hint_y=None, height=56, spacing=10)
        open_btn = Button(text="Otwórz PDF / DOCX", size_hint_x=0.45)
        open_btn.bind(on_press=self.open_file_dialog)
        self.status_label = Label(text="Wybierz plik", halign="left", valign="middle")
        self.status_label.bind(size=self._sync_label_text_size)
        top_bar.add_widget(open_btn)
        top_bar.add_widget(self.status_label)
        root.add_widget(top_bar)

        # Obszar przewijania dokumentu
        self.scroll = ScrollView(do_scroll_x=False, do_scroll_y=True)
        self.content_box = BoxLayout(
            orientation="vertical",
            size_hint_y=None,
            spacing=12,
            padding=[4, 4, 4, 24],
        )
        self.content_box.bind(minimum_height=self.content_box.setter("height"))
        self.scroll.add_widget(self.content_box)
        root.add_widget(self.scroll)

        if platform == "android":
            self._request_android_permissions()

        return root

    def _sync_label_text_size(self, instance, value):
        instance.text_size = value

    def _request_android_permissions(self):
        try:
            from android.permissions import Permission, request_permissions
            request_permissions([
                Permission.READ_EXTERNAL_STORAGE,
                Permission.READ_MEDIA_IMAGES,
                Permission.READ_MEDIA_DOCUMENT,
            ])
        except Exception:
            pass

    def open_file_dialog(self, _instance):
        start_path = "/sdcard" if platform == "android" else os.path.expanduser("~")
        if not os.path.exists(start_path):
            start_path = os.getcwd()

        chooser = FileChooserIconView(
            path=start_path,
            filters=["*.pdf", "*.docx", "*.doc"],
        )

        layout = BoxLayout(orientation="vertical", spacing=8, padding=8)
        layout.add_widget(chooser)

        btns = BoxLayout(size_hint_y=None, height=48, spacing=8)
        cancel_btn = Button(text="Anuluj")
        select_btn = Button(text="Otwórz")
        btns.add_widget(cancel_btn)
        btns.add_widget(select_btn)
        layout.add_widget(btns)

        popup = Popup(title="Wybierz dokument", content=layout, size_hint=(0.95, 0.9))
        cancel_btn.bind(on_press=popup.dismiss)

        def on_select(_btn):
            if chooser.selection:
                popup.dismiss()
                self.load_document(chooser.selection[0])

        select_btn.bind(on_press=on_select)
        popup.open()

    def load_document(self, filepath: str):
        self.content_box.clear_widgets()
        ext = os.path.splitext(filepath)[1].lower()
        self.status_label.text = os.path.basename(filepath)

        try:
            if ext == ".pdf":
                self._render_pdf(filepath)
            elif ext == ".docx":
                self._render_docx(filepath)
            elif ext == ".doc":
                self._add_text_block(
                    "Format .doc (binarny) nie jest obsługiwany bezpośrednio w czystym Pythonie.\n"
                    "Zapisz plik jako .docx lub .pdf albo użyj konwersji po stronie serwera/systemu."
                )
            else:
                self._add_text_block(f"Nieobsługiwany format: {ext}")
        except Exception as exc:
            self._add_text_block(f"Błąd podczas otwierania pliku:\n{exc}")

        self.scroll.scroll_y = 1

    def _render_pdf(self, filepath: str):
        doc = fitz.open(filepath)
        zoom = 1.5  # kompromis między ostrością a pamięcią RAM na telefonie
        matrix = fitz.Matrix(zoom, zoom)

        for page_index in range(len(doc)):
            page = doc.load_page(page_index)
            pix = page.get_pixmap(matrix=matrix, alpha=False)
            png_bytes = pix.tobytes("png")
            core_img = CoreImage(io.BytesIO(png_bytes), ext="png")

            aspect = core_img.height / max(core_img.width, 1)
            img_widget = Image(
                texture=core_img.texture,
                size_hint_y=None,
                allow_stretch=True,
                keep_ratio=True,
            )
            # Dopasowanie wysokości do aktualnej szerokości kontenera
            img_widget.height = max(300, self.scroll.width * aspect)
            self.scroll.bind(
                width=lambda _inst, w, wdg=img_widget, asp=aspect: setattr(wdg, "height", max(300, w * asp))
            )
            self.content_box.add_widget(img_widget)

        doc.close()

    def _render_docx(self, filepath: str):
        doc = Document(filepath)
        paragraphs = [p.text.strip() for p in doc.paragraphs if p.text.strip()]

        if not paragraphs:
            self._add_text_block("(Dokument DOCX nie zawiera tekstu w akapitach.)")
            return

        full_text = "\n\n".join(paragraphs)
        self._add_text_block(full_text)

    def _add_text_block(self, text: str):
        lbl = Label(
            text=text,
            size_hint_y=None,
            halign="left",
            valign="top",
            padding=[8, 8],
        )
        lbl.bind(
            width=lambda instance, width: setattr(instance, "text_size", (width - 16, None)),
            texture_size=lambda instance, size: setattr(instance, "height", size[1] + 16),
        )
        self.content_box.add_widget(lbl)


if __name__ == "__main__":
    DocumentViewerApp().run()