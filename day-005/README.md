
# Day 5 - Introduction to Django ORM

## Objective
Learn how to interact directly with the Nautobot database
using Python instead of writing SQL queries.

## Concepts Learned
- Nautobot interactive shell
- Django ORM and models
- QuerySets
- Filtering database objects
- CRUD operations (Create, Read, Update, Delete)

## Commands Practiced

Launch the Nautobot shell:

```bash
invoke nbshell
```

Retrieve all locations:

```python
Location.objects.all()
```

Filter locations by type:

```python
Location.objects.filter(location_type__name="Store")
```

Retrieve a specific location:

```python
Location.objects.get(name="Charlotte")
```

Update a location:

```python
charlotte = Location.objects.get(name="Charlotte")
charlotte.description = "New Site"
charlotte.validated_save()
```

## What I Learned
Django ORM allows me to interact with database records
as Python objects instead of writing raw SQL queries.

This is useful for network automation because I can
retrieve, create, and modify network infrastructure
records programmatically.
