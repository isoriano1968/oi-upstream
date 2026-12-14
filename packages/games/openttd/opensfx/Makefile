#
# This file and its contents are supplied under the terms of the
# Common Development and Distribution License ("CDDL"). You may
# only use this file in accordance with the terms of the CDDL.
#
# A full copy of the text of the CDDL should have accompanied this
# source. A copy of the CDDL is also available via the Internet at
# http://www.illumos.org/license/CDDL.
#

#
# Copyright 2016 Jim Klimov <jimklimov@gmail.com>
#

BUILD_STYLE=	archive
BUILD_BITS=	NO_ARCH
include ../../../../make-rules/shared-macros.mk

COMPONENT_NAME=		opensfx
COMPONENT_VERSION=	1.0.3
# 1: oi-local rebuild of the update (the published revision)
COMPONENT_REVISION=	1
COMPONENT_PROJECT_URL=	https://github.com/OpenTTD/OpenSFX
COMPONENT_FMRI=		games/openttd/$(COMPONENT_NAME)
COMPONENT_SRC=		$(COMPONENT_NAME)-$(COMPONENT_VERSION)
COMPONENT_ARCHIVE=	$(COMPONENT_SRC)-all.zip
COMPONENT_ARCHIVE_HASH=	\
	sha256:e0a218b7dd9438e701503b0f84c25a97c1c11b7c2f025323fb19d6db16ef3759
COMPONENT_ARCHIVE_URL=	https://cdn.openttd.org/$(COMPONENT_NAME)-releases/$(COMPONENT_VERSION)/$(COMPONENT_ARCHIVE)
COMPONENT_LICENSE=	CC-BY-SA-3.0 AND (GPL-2.0-or-later OR CDDL-1.1)
COMPONENT_LICENSE_FILE=	license.txt
COMPONENT_SUMMARY=	Opensource sound set for OpenTTD
COMPONENT_CLASSIFICATION=	Applications/Games

TEST_TARGET=	$(NO_TESTS)
include $(WS_MAKE_RULES)/common.mk

# The release zip holds a single tar with the base set files.
COMPONENT_POST_UNPACK_ACTION += \
	$(GTAR) -C $(COMPONENT_DIR) -xf $(COMPONENT_DIR)/$(COMPONENT_SRC).tar ; \
	$(RM) $(COMPONENT_DIR)/$(COMPONENT_SRC).tar ;

# OpenTTD finds base sets in its global data directory.
OPENTTD_BASESET_DIR=	$(PROTOUSRSHAREDIR)/openttd/baseset/$(COMPONENT_SRC)

build:	prep

install: build
	$(MKDIR) $(OPENTTD_BASESET_DIR)
	$(CP) $(SOURCE_DIR)/* $(OPENTTD_BASESET_DIR)

# Auto-generated dependencies
