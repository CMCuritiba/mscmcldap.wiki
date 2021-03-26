# Alterar hosts e user caso necessário
```bash
def staging():
	env.hosts = ['staging']
	env.environment = 'staging'	
	env.user = 'suporte'
	env.virtualenv = '/usr/share/envs/{}'.format(ENV_NAME)
	env.activate = 'source /usr/share/envs/{}/bin/activate'.format(ENV_NAME)
	env.wwwdata = 'www-data'
	env.python_location = '/usr/bin/python3.5'

def production():
	env.hosts = ['sucupira']
	env.environment = 'production'	
	env.user = 'suporte'
	env.virtualenv = '/usr/share/envs/{}'.format(ENV_NAME)
	env.activate = 'source /usr/share/envs/{}/bin/activate'.format(ENV_NAME)
	env.wwwdata = 'www-data'
	env.python_location = '/usr/bin/python3.5'
```

# Instalação do Zero (máquinas novas)
Trocar staging por production de acordo com o ambiente.
```bash
fab staging bootstrap
fab staging git_update
fab staging manage_makemigrations
fab staging manage_migrate
fab staging manage_collectstatic
fab staging update_autenticacao
fab staging cria_links
fab staging restart_nginx_supervisor
```

# Atualização do sistema
Trocar staging por production de acordo com o ambiente.
```bash
fab staging git_update
fab staging manage_makemigrations
fab staging manage_migrate
fab staging manage_collectstatic
fab staging update_autenticacao
fab staging restart_nginx_supervisor
```