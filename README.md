# awesome-django

Django resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [docs.djangoproject.com](https://docs.djangoproject.com/)
- [www.django-rest-framework.org](https://www.django-rest-framework.org/)
- [pytest-django.readthedocs.io](https://pytest-django.readthedocs.io/)
- [django-filter.readthedocs.io](https://django-filter.readthedocs.io/)

## Practical comparison

List authors and recent posts. Record query counts with one author and twenty authors.

Compare select_related and prefetch_related for different relation cardinalities.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
