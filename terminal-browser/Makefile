VERSION := 0.20.0
REVISION := 1
SUITE ?= noble
ARCH ?= $(shell dpkg --print-architecture)
PACKAGE = dist/terminal-browser_$(VERSION)-$(REVISION)_$(SUITE)_$(ARCH).deb
IMAGE = $(if $(filter noble,$(SUITE)),ubuntu:noble,debian:$(SUITE))

.PHONY: help version build test
help:
	@printf '%s\n' 'make terminal-browser build [SUITE=noble|bookworm] [ARCH=arm64|amd64]' 'make terminal-browser test'
version:
	@printf '%s\n' '$(VERSION)-$(REVISION)'
build:
	scripts/build $(VERSION) $(REVISION) $(SUITE) $(ARCH) $(PACKAGE)
test: build
	docker run --init --rm --platform linux/$(ARCH) -v "$(CURDIR)/$(PACKAGE):/tmp/terminal-browser.deb:ro" $(IMAGE) sh -ec '\
		apt-get update; \
		apt-get install -y /tmp/terminal-browser.deb; \
		test "$$(terminal-browser --version)" = "terminal-browser v$(VERSION)"; \
		ldd /usr/lib/terminal-browser/electron/pixel > /tmp/pixel-libraries; \
		if grep "not found" /tmp/pixel-libraries; then exit 1; fi; \
		apt-get remove -y terminal-browser; \
		test ! -e /usr/bin/terminal-browser; \
		test ! -e /usr/lib/terminal-browser/electron/pixel'
