# SurfacePHP RichEditor

Native structured rich text editor. Install `surfacephp/rich-editor` from a private Composer repository
and rebuild your native app. The package selects the NSH `rich-editor`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\RichEditor\RichEditor;

RichEditor::view('document');
```

Use a document array for initial content. Read the current document with RichEditor::document after mounting.

Use the returned node in your SurfacePHP component tree.
