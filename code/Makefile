.PHONY : show-setup-teardown show-debug

show-setup-teardown:
	pytest --setup-show

show-debug:
	pytest --setup-show --log-cli-level=DEBUG --log-format="%(levelname)s %(message)s"

show-pylint:
	pytest --pylint --disable-warnings
