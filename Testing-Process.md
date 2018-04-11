As of Apr-12018, I (M. Mulich) use these instructions to test this project. They aren't the instructions to fully test the code, but they work quickly and effectively for developer testing purposes.

### Pre-steps

1. Start the docker machine: ``docker-machine start``
1. Set the docker environment variables: ``eval $(docker-machine env)``
1. Set up the local python environment: ``make pyenv PYTHON_VERSION=2``
1. Source the local python virtual environment: ``source .state/env/bin/activate``

### Environment setup

1. Build the Docker container: ``make build`` or ``docker-compose build``
1. Run the container with the local code mounted (see ``docker-compose.yml``): ``docker-compose up -d db``
1. If you'd like to see the output run: ``docker-compose logs -f db``
1. Reassign permissions for ``rhaptos``: ``docker-compose exec db psql -h db -U postgres -c "ALTER USER rhaptos WITH SUPERUSER;"`` (unfortunately the tests require superuser to function correctly. I'll try to correct this in the future.)

### Run the tests

```sh
# Use these lines to setup the testing environment
export DB_URL="postgresql://rhaptos@$(docker-machine ip):5432/repository"
export AS_VENV_IMPORTABLE=0
source .state/env/bin/activate
# Then use the follow line repeatedly to run the tests
python -m pytest -vv --pdb
```
