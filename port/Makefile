COMMENT =	send mail when jobs stop checking in

V =		1.2
DISTNAME =	deadman-${V}

CATEGORIES =	sysutils

HOMEPAGE =	https://github.com/strandkip/deadman

MAINTAINER =	Joe Abley <jabley@strandkip.nl>

# ISC
PERMIT_PACKAGE =	Yes

# uses pledge() and unveil()
WANTLIB =	c

DEBUG_PACKAGES =	${BUILD_PACKAGES}

SITES =		https://github.com/strandkip/deadman/releases/download/v${V}/

.include <bsd.port.mk>
