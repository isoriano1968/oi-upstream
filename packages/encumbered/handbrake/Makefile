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
# Copyright 2026 isoriano1968
#

include ../../../make-rules/shared-macros.mk

COMPONENT_NAME=		HandBrake
COMPONENT_VERSION=	1.11.2
COMPONENT_REVISION=	1
COMPONENT_SUMMARY=	HandBrake video transcoder
COMPONENT_PROJECT_URL=	https://handbrake.fr
COMPONENT_SRC=		$(COMPONENT_NAME)-$(COMPONENT_VERSION)
COMPONENT_ARCHIVE=	$(COMPONENT_SRC)-source.tar.bz2
COMPONENT_ARCHIVE_URL=	https://github.com/HandBrake/HandBrake/releases/download/$(COMPONENT_VERSION)/$(COMPONENT_ARCHIVE)
COMPONENT_ARCHIVE_HASH=	sha256:12b046350f2422dc28783ff94229aff4ba5fe5e683431e057355d36163b2593a
COMPONENT_FMRI=		media/handbrake
COMPONENT_CLASSIFICATION=Applications/Sound and Video
COMPONENT_LICENSE=	GPL-2.0-only
COMPONENT_LICENSE_FILE=	COPYING

COMPONENT_FMRI.cli=	media/handbrake/cli
COMPONENT_SUMMARY.cli=	$(COMPONENT_SUMMARY) (command line)

include $(WS_MAKE_RULES)/encumbered.mk
include $(WS_MAKE_RULES)/common.mk

# HandBrake's configure is its own Python script: it takes only its own
# options (no autoconf directories, no CC=... arguments).  The patches make
# it use the system libraries instead of the bundled contrib sources.
CONFIGURE_OPTIONS =	--prefix=$(CONFIGURE_PREFIX)
CONFIGURE_OPTIONS +=	--disable-df-fetch
CONFIGURE_OPTIONS +=	--disable-df-verify
CONFIGURE_OPTIONS +=	--enable-x265
CONFIGURE_OPTIONS +=	--disable-libdovi
CONFIGURE_OPTIONS +=	--disable-numa
CONFIGURE_OPTIONS +=	--disable-nvenc
CONFIGURE_OPTIONS +=	--disable-qsv
CONFIGURE_OPTIONS +=	--disable-vce
CONFIGURE_OPTIONS +=	--enable-gtk

# HandBrake 1.11 is written for FFmpeg 8; the default FFmpeg is 9, and
# FFmpeg 8's pkg-config files (headers in /usr/include/ffmpeg-8,
# -lavcodec8 ...) are in their own directory.
PKG_CONFIG_PATH.prepend +=	$(PKG_CONFIG_DIR.$(BITS))/ffmpeg-8

# its make files take the compiler flags from the environment
COMPONENT_BUILD_ENV +=	CFLAGS="$(CFLAGS)"
COMPONENT_BUILD_ENV +=	CXXFLAGS="$(CXXFLAGS)"
COMPONENT_BUILD_ENV +=	LDFLAGS="$(LDFLAGS)"
COMPONENT_BUILD_ENV +=	PKG_CONFIG_PATH="$(PKG_CONFIG_PATH)"
COMPONENT_INSTALL_ENV +=	PKG_CONFIG_PATH="$(PKG_CONFIG_PATH)"

# libhb calls x265 itself and through FFmpeg 8's libavcodec, so both must
# use the same libx265: two x265 versions in one process clash.  Stop when
# libx265.so (from library/video/x265) is another x265 than the one
# libavcodec is linked with; then install the library/video/x265 version
# that matches it.
COMPONENT_PRE_CONFIGURE_ACTION += \
	x265_ffmpeg=$$(/usr/bin/elfdump -d $(USRLIBDIR.$(BITS))/libavcodec8.so | \
	    $(GNU_GREP) -o 'libx265\.so\.[0-9]*') ; \
	x265_devel=$$(/usr/bin/readlink $(USRLIBDIR.$(BITS))/libx265.so) ; \
	if [ "$$x265_ffmpeg" != "$$x265_devel" ] ; then \
	    echo "FFmpeg 8 uses $$x265_ffmpeg, libx265.so is $$x265_devel" ; \
	    exit 1 ; \
	fi ;

# HandBrake has no test suite.
TEST_TARGET =	$(NO_TESTS)

# Build dependencies
REQUIRED_PACKAGES +=	developer/build/meson
REQUIRED_PACKAGES +=	developer/build/ninja
# Auto-generated dependencies
REQUIRED_PACKAGES += $(JPEG_IMPLEM_PKG)
REQUIRED_PACKAGES += codec/libtheora
REQUIRED_PACKAGES += codec/svt-av1
REQUIRED_PACKAGES += developer/ffmpeg-8
REQUIRED_PACKAGES += library/desktop/gdk-pixbuf
REQUIRED_PACKAGES += library/desktop/gtk4
REQUIRED_PACKAGES += library/desktop/pango
REQUIRED_PACKAGES += library/ffmpeg-8
REQUIRED_PACKAGES += library/glib2
REQUIRED_PACKAGES += library/jansson
REQUIRED_PACKAGES += library/libvorbis
REQUIRED_PACKAGES += library/libxml2
REQUIRED_PACKAGES += library/video/libass
REQUIRED_PACKAGES += library/video/libbluray
REQUIRED_PACKAGES += library/video/libdvdnav
REQUIRED_PACKAGES += library/video/libdvdread
REQUIRED_PACKAGES += library/video/x264
REQUIRED_PACKAGES += library/video/x265
REQUIRED_PACKAGES += library/video/x265-41
REQUIRED_PACKAGES += system/library
REQUIRED_PACKAGES += system/library/math
