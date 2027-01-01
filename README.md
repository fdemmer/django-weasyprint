# Django-WeasyPrint

[![Build](https://github.com/fdemmer/django-weasyprint/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/fdemmer/django-weasyprint/actions?workflow=CI)
[![Coverage](https://codecov.io/github/fdemmer/django-weasyprint/branch/main/graph/badge.svg?token=aF7vd6Cx2P)](https://codecov.io/github/fdemmer/django-weasyprint)
[![PyPI Download](https://img.shields.io/pypi/v/django-weasyprint.svg)](https://pypi.python.org/pypi/django-weasyprint/)
[![PyPI Python Versions](https://img.shields.io/pypi/pyversions/django-weasyprint.svg)](https://pypi.python.org/pypi/django-weasyprint/)
[![PyPI License](https://img.shields.io/pypi/l/django-weasyprint.svg)](https://pypi.python.org/pypi/django-weasyprint/)

A [Django] [WeasyPrint] integration providing class-based view and response
class for generating PDF from templates.


## Installation

Install and update using [pip]:

```
pip install -U django-weasyprint
```

[WeasyPrint] is automatically installed as a dependency of this package.
If you run into any problems be sure to check their [install instructions](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#installation) for help!

> **Tip:** In version 53 WeasyPrint switched to [pydyf] as PDF generator instead of Cairo.
> With that change PNG output was dropped and you might encounter other
> changes in the generated PDF.
>
> You can continue using WeasyPrint/Cairo by installing django-weasyprint 1.x!


## Usage

Use `WeasyTemplateView` as class based view base class or the
mixin `WeasyTemplateResponseMixin` on a `TemplateView` (or subclass
thereof).


## Example

```python
# views.py
import functools

from django.conf import settings
from django.views.generic import DetailView

from django_weasyprint import WeasyTemplateResponseMixin
from django_weasyprint.views import WeasyTemplateResponse
from django_weasyprint.utils import DjangoURLFetcher

class MyDetailView(DetailView):
    # vanilla Django DetailView
    template_name = 'mymodel.html'

class CustomURLFetcher(DjangoURLFetcher):
    # rewrite requests for CDN URLs to file path in STATIC_ROOT to use local file
    def fetch(self, url, headers=None):
        cloud_storage_url = 'https://s3.amazonaws.com/django-weasyprint/static/'
        if url.startswith(cloud_storage_url):
            url = 'file://' + url.replace(cloud_storage_url, settings.STATIC_URL)
        return super().fetch(url, headers)

class CustomWeasyTemplateResponse(WeasyTemplateResponse):
    # use custom URLFetcher in response class
    url_fetcher_class = CustomURLFetcher

    # customized response class to pass a kwarg to already custom URLFetcher
    def get_url_fetcher(self, *args, **kwargs):
        # disable host and certificate check
        context = ssl.create_default_context()
        context.check_hostname = False
        context.verify_mode = ssl.CERT_NONE
        kwargs['ssl_context'] = context
        return self.url_fetcher_class(*args, **kwargs)

class PrintView(WeasyTemplateResponseMixin, MyDetailView):
    # output of MyDetailView rendered as PDF with hardcoded CSS
    pdf_stylesheets = [
        settings.STATIC_ROOT + 'css/app.css',
    ]
    # show pdf in-line (default: True, show download dialog)
    pdf_attachment = False
    # custom response class with CustomURLFetcher and ssl_context
    response_class = CustomWeasyTemplateResponse

class DownloadView(WeasyTemplateResponseMixin, MyDetailView):
    # suggested filename (is required for attachment/download!)
    pdf_filename = 'foo.pdf'
    # set PDF variant to 'pdf/ua-1' (see weasyprint.DEFAULT_OPTIONS)
    pdf_options = {'pdf_variant': 'pdf/ua-1'}

class DynamicNameView(WeasyTemplateResponseMixin, MyDetailView):
    # dynamically generate filename
    def get_pdf_filename(self):
        return 'foo-{at}.pdf'.format(
            at=timezone.now().strftime('%Y%m%d-%H%M'),
        )

def simple_function_view(request):
    # minimal boilerplate usage :)
    return WeasyTemplateResponse(request, 'example.html', context={})
```

To render a PDF outside a view, give the worker access to the templates,
static files and the same storage as the web app. For example, with Celery:

```python
# tasks.py
from uuid import uuid4

import weasyprint
from celery import shared_task
from django.core.files.base import ContentFile
from django.core.files.storage import default_storage
from django.template.loader import render_to_string

from django_weasyprint.utils import DjangoURLFetcher

@shared_task
def generate_pdf():
    weasy_html = weasyprint.HTML(
        string=render_to_string('mymodel.html'),
        url_fetcher=DjangoURLFetcher(),
        base_url='file://',
    )
    name = f'reports/{uuid4().hex}.pdf'
    return default_storage.save(name, ContentFile(weasy_html.write_pdf()))
```

Queue the task with `result = generate_pdf.delay()`. With [Django Tasks] on
Django 6.0+, use `from django.tasks import task` and `@task` in place of
Celery's import and decorator, then call `result = generate_pdf.enqueue()`.
Django runs tasks inline by default, so configure a backend with a worker.

If the backend stores results, keep `result.id` on the report record. After
the task succeeds, use the name it returned (`result.result` in Celery or
`result.return_value` in Django Tasks). Storage can change the filename.
Open it with `default_storage.open(name, 'rb')`. Keep sensitive PDFs in private
storage and check access before serving them.

```html
<!-- mymodel.html -->
{% load static %}
<!doctype html>
<html>
    <head>
        <!-- Use "static" template tag and configure STATIC_URL as usual. -->
        <link rel="stylesheet" href="{% static 'css/app.css' %}" />
    </head>
    <body>
        Hello PDF-world!
    </body>
</html>
```


## Settings

By default `WeasyTemplateResponse` determines the `base_url` for
[weasyprint.HTML] and [weasyprint.CSS] automatically using Django's
`request.build_absolute_uri()`.

To disable that set `WEASYPRINT_BASEURL` to a fixed value, e.g.:

```python
# Disable prefixing relative URLs with request.build_absolute_uri().
# Instead, handle them as absolute file paths.
WEASYPRINT_BASEURL = '/'
```


## Changelog

See [CHANGELOG.md]


## Links

- Releases: https://pypi.python.org/pypi/django-weasyprint
- Issue tracker: https://github.com/fdemmer/django-weasyprint/issues
- Code: https://github.com/fdemmer/django-weasyprint


[pip]: https://pip.pypa.io/en/stable/quickstart
[Django]: https://www.djangoproject.com
[Django Tasks]: https://docs.djangoproject.com/en/stable/topics/tasks/
[WeasyPrint]: http://weasyprint.org
[pydyf]: https://doc.courtbouillon.org/pydyf/stable/
[weasyprint.HTML]: https://doc.courtbouillon.org/weasyprint/stable/api_reference.html?highlight=base_url#weasyprint.HTML
[weasyprint.CSS]: https://doc.courtbouillon.org/weasyprint/stable/api_reference.html?#weasyprint.CSS
[CHANGELOG.md]: https://github.com/fdemmer/django-weasyprint/blob/main/CHANGELOG.md
