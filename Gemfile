source 'https://rubygems.org'

ruby '~> 3.3.0'

# Use a standalone Jekyll build for local previews and CI. GitHub Pages
# deploys from main with its own Jekyll and Sass versions.
gem 'jekyll', '~> 4.4.1'
gem 'kramdown-parser-gfm', '~> 1.1'

group :jekyll_plugins do
    gem 'jekyll-seo-tag'
    gem 'jekyll-gist'
    gem 'jekyll-feed'
    gem 'jemoji'
    gem "jekyll-paginate-v2", "~> 3.0"
end

group :test do
    gem 'html-proofer', '~> 5.2'
    gem 'bundler-audit', '~> 0.9'
end

gem "webrick", "~> 1.8"
