# Copyright 2026 Robert Bosch GmbH
#
# SPDX-License-Identifier: Apache-2.0

DSE_CLIB_REPO ?= https://github.com/boschglobal/dse.clib
DSE_CLIB_VERSION ?= 1.1.9
export DSE_CLIB_URL ?= $(DSE_CLIB_REPO)/raw/refs/tags/v$(DSE_CLIB_VERSION)/dse/clib/util/ascii85.c

.PHONY: update
update:
	mkdir -p code
	@set -eu; source=$$(mktemp code/.ascii85.XXXXXX); \
	trap 'rm -f "$$source"' EXIT; \
	curl -fSL "$(DSE_CLIB_URL)" -o "$$source"; \
	test -s "$$source"; chmod 644 "$$source"; mv "$$source" code/ascii85.c
