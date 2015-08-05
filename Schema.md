
```
Table: isite_images
- id
- filename
- type
- title
- description
- topic_id
- keyword
- topic_title
- site_title
- s3_key
- s3_bucket
- s3_date_imported

Table: lticourse_images
- id
- course_id
- image_id (FK to isite_images.id)
```

Note: depends on the LTICourse model in [django-app-lti](https://github.com/Harvard-ATG/django-app-lti/blob/master/django_app_lti/models.py). Example usage:

```python
from django_app_lti.models import LTICourse
# your code here
```