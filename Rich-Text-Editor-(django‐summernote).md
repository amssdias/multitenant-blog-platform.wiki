# Rich Text Editor (django-summernote)

Bloggies uses **django-summernote** as its rich text editor for writing and editing post content.

This page explains:
- Why this library was chosen
- How it is configured in Bloggies
- How developers should use it correctly
- Important constraints and conventions


## Why django-summernote?

`django-summernote` was chosen because:
- It integrates cleanly with Django forms and admin
- It supports rich HTML content (headings, links, images, lists, etc.)
- It is mature, well-maintained, and widely used
- It allows future extensibility (custom toolbars, storage backends)

The goal is to provide a **simple but powerful writing experience** without introducing unnecessary frontend complexity.


## Where it is used

Currently, `django-summernote` is used for:
- Creating blog posts
- Editing blog post content

The editor is **not** intended for:
- Comments
- Short text fields
- User bios or metadata fields

## Configuration Overview

The editor is configured globally in Django settings.

Key configuration points:
- Summernote is enabled only where explicitly used
- Uploaded assets (images, attachments) are handled via Django storage
- HTML output is trusted but sanitized at render time

Relevant settings live in:

```
settings/base.py
```

## Usage Guidelines (IMPORTANT)

### Forms
When adding or modifying forms that require rich text:

- Use `SummernoteWidget`
- Do NOT manually inject raw HTML editors
- Do NOT create custom JS-based editors

Example pattern:
```python
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ("title", "content")
        widgets = {
            "title": forms.TextInput(attrs={"class": "form-control", "placeholder": "Enter your post title"}),
            "content": SummernoteWidget(),
        }
```

## Models

- Rich text fields should be stored as `TextField`

## Rendering Content in Templates

Summernote content is stored as HTML.
When rendering content:

- Always use the safe filter explicitly
- Rendering raw content without safe is incorrect

Example:
```
{{ post.content|safe }}
```
⚠️ Important:
Never apply safe to user-generated content unless it is known to originate from Summernote.

## Extending or Modifying the Editor

If changes are needed (toolbar options, plugins, upload behavior):
- Update Summernote configuration in settings
- Keep changes centralized
- Document the change in this Wiki page

Avoid:
- Per-view customization
- Inline JavaScript overrides
- Editor configuration scattered across the codebase

## Documentation

- [Summernote](https://summernote.org/)
- [Django summernotes](https://github.com/lqez/django-summernote)
