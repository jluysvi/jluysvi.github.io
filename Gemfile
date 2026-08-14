source "https://rubygems.org"

# The github-pages gem (jekyll 3.9 + liquid 4.0.3) is incompatible with
# Ruby >= 3.2 (String#untaint was removed) and does not support Ruby 4.0.
# Use Jekyll 4.x locally instead; GitHub Pages classic builds use their own
# pinned environment on their servers.
gem "jekyll", "~> 4.4"
gem "minima", "~> 2.5"
gem "webrick", "~> 1.8"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-seo-tag", "~> 2.8"
end

# Default gems removed from the Ruby 3.4+/4.0 standard library
gem "csv"
gem "bigdecimal"
gem "base64"
