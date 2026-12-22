[app]
title = PDF & DOCX Viewer
package.name = pdfdocviewer
package.domain = org.example.pdfdocviewer
source.dir = .
source.include_exts = py,png,jpg,kv,atlas
version = 0.1
requirements = python3,kivy,pymupdf,python-docx,pillow
orientation = portrait
fullscreen = 0

android.permissions = INTERNET,READ_EXTERNAL_STORAGE,WRITE_EXTERNAL_STORAGE
android.api = 33
android.accept_sdk_license = True