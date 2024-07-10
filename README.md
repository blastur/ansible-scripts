# ansible-scripts

## Setting up workstations

Scripts to setup workstations using ansible. Run bootstrap.sh to 
automatically deploy appropriate ansible playbook based on hostname.

See https://bootstrap.mag32.net/ for usage information.

## Managing servers

Servers are managed using ansible remotely:

	$ ansible-playbook -i servers -u root servers.yml