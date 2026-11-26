#
# Copyright (C) 2026 Daaf Wassenaar <contact@daaf.dev>
# License: MIT
#

ifndef KERNEL_VERSION
$(error KERNEL_VERSION is not set)
endif
KERNEL_BUILD_DIR := /usr/lib/modules/$(KERNEL_VERSION)/build

WORKDIR := /tmp/kernel-source
OUTPUT := $(CURDIR)/panel-ilitek-ili9881c.c
TARGET := drivers/gpu/drm/panel/panel-ilitek-ili9881c.c

# Override this if the source RPM you need doesn't match the installed kernel-core.
KERNEL_NEVRA ?= $(shell rpm -q kernel-core --qf '%{NAME}-%{VERSION}-%{RELEASE}.%{ARCH}')

SHELL := /bin/bash
.SHELLFLAGS := -euo pipefail -c
.ONESHELL:

obj-m += panel-ilitek-ili9881c.o

.PHONY: all source patch install clean

all: patch
	$(MAKE) -C $(KERNEL_BUILD_DIR) M=$(CURDIR) modules

source:
	@mkdir -p "$(WORKDIR)"
	trap 'rm -rf "$(WORKDIR)"' EXIT
	cd "$(WORKDIR)"
	dnf download --source "$(KERNEL_NEVRA)"
	SRPM=$$(find . -maxdepth 1 -name '*.src.rpm' -print -quit)
	test -n "$$SRPM"
	rpm2cpio "$$SRPM" | cpio --extract --make-directories --preserve-modification-time
	while IFS= read -r -d '' archive; do
		member=$$(tar -tf "$$archive" 2>/dev/null | grep -F -m1 "$(TARGET)" || true)
		if [ -n "$$member" ]; then
			tar -xOf "$$archive" "$$member" > "$(OUTPUT)"
			test -s "$(OUTPUT)"
			echo "Extracted $$member to $(OUTPUT)"
			exit 0
		fi
	done < <(find "$(WORKDIR)" -type f -print0)
	echo "Panel source file not found in the SRPM archives" >&2
	exit 1


patch: source
	@cd "$(CURDIR)"
	found=0
	for patch_file in *.patch; do
		[ -f "$$patch_file" ] || continue
		found=1
		echo "Checking $$patch_file"
		git apply --check "$$patch_file"
		git apply "$$patch_file"
		echo "Applied $$patch_file"
	done
	test "$$found" -eq 1 || { echo "No .patch files found" >&2; exit 1; }

install: all
	$(MAKE) -C $(KERNEL_BUILD_DIR) M=$(CURDIR) modules_install

clean:
	$(MAKE) -C $(KERNEL_BUILD_DIR) M=$(CURDIR) clean