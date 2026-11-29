source 'https://rubygems.org'

group :jekyll_plugins do
  gem 'jekyll'
  gem 'jekyll-feed'
  gem 'jekyll-sitemap'
  gem 'jekyll-redirect-from'
  gem 'jekyll-gist'
  gem 'jekyll-paginate'
  gem 'jemoji'
  gem 'webrick', '~> 1.8'
end

# NOTE (local dev): 'github-pages' hard-pins jekyll 3.9.0 / liquid 4.0.3,
# which call Object#tainted? — removed in Ruby 3.2+. That combo cannot run
# on modern Ruby (this affects the Dockerfile's `ruby:3.2` image and the
# .github/workflows/jekyll-build.yml CI job too, not just local dev).
# Commented out here so `bundle install`/`jekyll serve` work locally; the
# theme is vendored in this repo (no remote_theme), so nothing depends on
# github-pages for that. See README/skill notes for the permanent fix.
# gem 'github-pages'
gem 'connection_pool', '2.5.0'

# Ruby 3.4+ removed these from default gems; keep them explicit so jekyll's
# dependency chain (liquid, kramdown, etc.) always finds them.
gem 'csv'
gem 'base64'
gem 'logger'
gem 'bigdecimal'
gem 'ostruct'
gem 'rexml'
gem 'mutex_m'
