# frozen_string_literal: true

# Toolchain for this profile: plain Ruby (pinned in mise.toml, installed with
# `mise install`) plus gems. No omnibus package and no Chef license.
#
# Why the Cinc Auditor builds from rubygems.cinc.sh instead of the Chef builds
# of the same gems from rubygems.org:
#   * The Chef-built inspec-core gem hardcodes Inspec::Dist::EXEC_NAME = "inspec".
#     In InSpec 7 that constant switches on EULA acceptance (license-acceptance)
#     and a Chef license-key check (chef-licensing) in InspecCLI.start,
#     Inspec::Runner and Inspec::Shell. Only -h/--help/-v/--version are exempt,
#     so `inspec check`, `inspec shell` and `inspec exec` stop without a key.
#     The Chef inspec-bin / inspec-core-bin wrapper gems are also published
#     under LicenseRef-Chef-EULA rather than Apache-2.0.
#   * Cinc rebuilds the same 7.x source under Apache-2.0 with
#     EXEC_NAME = "cinc-auditor", which bypasses every one of those checks.
#     There is no cinc-auditor* gem on rubygems.org; the rebuilds (inspec,
#     inspec-core, inspec-bin, cinc-auditor-bin, cinc-auditor-core-bin) are
#     only on https://rubygems.cinc.sh/, so they are pinned to that source.
#     inspec and inspec-core are listed in the same block so Bundler takes the
#     Cinc builds and not the identically-versioned Chef builds.
#   * inspec-bin (Cinc build) installs the `inspec` executable; cinc-auditor-bin
#     installs the `cinc-auditor` executable used by the Rakefile. Both are
#     thin wrappers around the same `inspec` gem, so they share one dependency
#     tree. The *-core-bin variants only ship a `cinc-auditor` executable.
source 'https://rubygems.org'

source 'https://rubygems.cinc.sh/' do
  gem 'inspec-bin', '~> 7.3'
  gem 'cinc-auditor-bin', '~> 7.3'
  gem 'inspec', '~> 7.3'
  gem 'inspec-core', '~> 7.3'
end

gem 'rake'
gem 'rubocop'

# Ruby 3.4 moved base64 out of the default gems; inspec-core/train-core require it.
gem 'base64'
