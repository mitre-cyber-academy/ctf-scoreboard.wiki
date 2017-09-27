## Files

+ Database config: `config/database.yml`
+ Secret keys: `config/secrets.yml`
+ Config of *development*, *test*, *production*: `config/environments/*.rb`.

## Environment

Test:

+ `S3_KEY`
+ `S3_SECRET`
+ `S3_BUCKET`

Production:

+ `RAILS_SERVE_STATIC_FILES`
+ `RAILS_LOG_TO_STDOUT`
+ `SENDGRID_USERNAME`
+ `SENDGRID_PASSWORD`
+ `APP_URL`

Secret:

+ `SECRET_KEY_BASE`

Boot:

+ `BUNDLE_GEMFILE`

Sentry:

+ `SENTRY_DSN`