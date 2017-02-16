
# Beaker Knowledge

## How to test a custom fact in your module using masterless puppet

```
cat > spec/fixtures/test_facter.rb <<'EOF'
#!/usr/bin/env ruby

require 'puppet'
require 'facter'

Puppet.initialize_settings

ORIG_FACTERLIB = ENV['FACTERLIB']
ENV['FACTERLIB'] = nil

Puppet.settings[:basemodulepath].split(':').each do |path|

  Dir.glob(path + "/**/lib/facter").map { |i| ENV['FACTERLIB'].nil? ? ENV['FACTERLIB'] = i : ENV['FACTERLIB'] += ':' + i }

end

# reload facter
Facter.clear

arg = ARGV[0]

puts Facter.value(arg.to_sym)

ENV['FACTERLIB'] = ORIG_FACTERLIB
EOF
```

```
cat > spec/fixtures/test_facter.sh <<'EOF'
#!/bin/bash

export PATH="/opt/puppetlabs/puppet/bin:/opt/puppetlabs/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:${PATH}"

/usr/bin/test_facter.rb $*
EOF
```

```
chmod 755 spec/fixtures/test_facter*
```

Now update your `spec/spec_helper_acceptance.rb` and add the following lines.
```
...

RSpec.configure do |c|
  # Project root
  proj_root = File.expand_path(File.join(File.dirname(__FILE__), '..'))
  module_name = File.basename(proj_root.split('-').last)

  ...

  # Configure all nodes in nodeset
  c.before :suite do
    # Install module and dependencies
    hosts.each do |host|

    ...

    scp_to(host, "#{proj_root}/spec/fixtures/test_facter.sh", '/usr/bin/test_facter.sh')
    scp_to(host, "#{proj_root}/spec/fixtures/test_facter.rb", '/usr/bin/test_facter.rb')

    copy_module_to(host, :source => proj_root, :module_name => module_name)

    ...

...
```

Finally, make an `beaker-rspec` assertion in your nodeset spec.  Here's a full nodeset spec for example purposes.
```
#cat spec/acceptance/influxdb_spec.rb

require 'spec_helper_acceptance'

describe 'influxdb', :unless => UNSUPPORTED_PLATFORMS.include?(fact('osfamily')) do

  context 'default parameters' do

    pp = <<-EOS

    class { 'influxdb':
      manage_repos => true,
    }

    EOS

    it 'should work with no errors' do
      apply_manifest(pp, :catch_failures => true)
      # wait because influxdb takes few seconds to start
      shell("/bin/sleep 5")
    end

    describe package('influxdb') do
      it { is_expected.to be_installed }
    end

    describe port('8086') do
      it { should be_listening }
    end

    describe process("influxd") do
      its(:user) { should eq "influxdb" }
    end

    # NOTE: Here is our custom facter test through beaker.
    describe command("/usr/bin/test_facter.sh influxdb_version") do
      its(:stdout) { is_expected.to eq "1.2.0\n" }
    end
  end

end
```