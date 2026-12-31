.DEFAULT_GOAL := help
.PHONY: help build package test

help:
	@printf '%s\n' 'build: build a package for SUITE and ARCH' 'test: build and smoke-test a package for this machine'
build:
	./scripts/build-package
package: build
test:
	./scripts/test-package
