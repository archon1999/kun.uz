# Kun.uz news archive

A Django project for collecting news articles and tracking how their view counts change. The [News model](backend/models.py) stores the title, body, URL, tags, views and two timestamps. One is the publication time on Kun.uz and the other is the time the article entered the database.

## Reading the code

The collection and maintenance functions are in [backend/tasks.py](backend/tasks.py).

| Function | Purpose |
| --- | --- |
| `parse_last_news` | Check for recent stories using the latest stored publication time. |
| `parse_and_create_news` | Extract article details and save a news record. |
| `parse_view` and `update_views` | Read and refresh the view counts on existing records. |
| `delete_old_news` | Remove records published more than seven days ago. |

[The initial migration](backend/migrations/0001_initial.py) shows the table layout. The parsing code uses Requests and Beautiful Soup and depends on the HTML structure of the site at the time it was written.
