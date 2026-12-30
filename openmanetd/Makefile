include $(TOPDIR)/rules.mk

PKG_NAME:=openmanetd

PKG_VERSION:=1.3.10
PKG_RELEASE:=23

PKG_SOURCE_PROTO:=git
# ghostnet-labs fork, main: release 1.3.10 plus the CM5 and Ghostnet V1
# board support, MT7916 detection, battery status, the unified UI (setup
# wizard handoff, LuCI proxy, secure session cookie, configurable
# firmware-update source), the V1 hardware manager with its PTT guard,
# the radio capacity gate (advisory by default) and channel migration
# (off by default), the aircraft/P25 scanner service (off by default),
# gossip-based mesh topology on BATMAN_V, the setup wizard's 5 GHz EUD
# access point default (D-055), the ATAK feed of node data as plain CoT
# (GHO-94), and jamming detection on every radio (GHO-93, read-only, on by
# default; reads `iw survey dump`, which iw-full in the image provides),
# the coverage map, phone onboarding (the /join page and ATAK APK and
# settings package served to phones, which openmanet-phone-portal opens),
# the mesh join without a reboot with MAC-derived mesh addresses and
# phone DHCP pools, weather stations shared over the mesh, the 32-bit
# coverage build fix (openmanetd #75), and offline ATAK map tiles served
# from every node with a disk cache in /srv/openmanet/tiles (openmanetd #80,
# GHO-95). The built web app comes from the static-bundles download below.
PKG_SOURCE_URL:=https://github.com/ghostnet-labs/openmanetd
PKG_SOURCE_VERSION:=dcbd922fe7a3cc3a4631e84466ad9bbc41f5b95d
PKG_HASH:=skip

PKG_LICENSE:=MIT
PKG_MAINTAINER:=Corey Wagehoft

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16 gc-sections lto

GO_PKG:=github.com/openmanet/openmanetd
# Ship only the daemon, not developer tools under scripts/.
GO_PKG_BUILD_PKG:=$(GO_PKG)
GO_PKG_LDFLAGS:=-s -w
GO_PKG_LDFLAGS_X:=github.com/openmanet/openmanetd/cmd.version=$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk
include ../lang/golang/golang-package.mk

# openmanetd no longer commits its built web app (static/, embedded with
# //go:embed): two PRs that rebuilt it always conflicted. Its CI publishes
# the build for every main commit to the static-bundles prerelease; fetch the
# one for the pinned commit. Older pins that still carry static/ ignore it.
OPENMANETD_STATIC:=openmanetd-static-$(PKG_SOURCE_VERSION).tar.gz

define Download/openmanetd-static
  FILE:=$(OPENMANETD_STATIC)
  URL:=https://github.com/ghostnet-labs/openmanetd/releases/download/static-bundles
  HASH:=skip
endef
$(eval $(call Download,openmanetd-static))

define Build/Prepare
	$(call Build/Prepare/Default)
	if [ ! -f $(PKG_BUILD_DIR)/static/index.html ]; then \
		mkdir -p $(PKG_BUILD_DIR)/static && \
		$(TAR) -C $(PKG_BUILD_DIR)/static -xzf $(DL_DIR)/$(OPENMANETD_STATIC); \
	fi
	# Without the web app the binary builds but serves nothing: fail instead.
	test -f $(PKG_BUILD_DIR)/static/index.html
endef

# miniaudio (via gen2brain/malgo) hardcodes -msse2 in its CGO flags for any
# GOARCH that isn't arm/arm64, breaking the mipsle cross-compile used by
# halowlink2 (ramips/mt7621) and ht-hd01-v2 (ramips/mt76x8). The noasm build
# tag falls back to scalar C. Documented in openmanetd's own CLAUDE.md.
#
# miniaudio also uses 64-bit atomics, which 32-bit MIPS has no instructions
# for, so gcc emits __atomic_*_8 calls that only libatomic provides. malgo
# adds -latomic for arm only. Link it explicitly on mipsle; without it the
# halowlink2 and ht-hd01-v2 links failed with "undefined reference to
# __atomic_load_8" once the CI build VM turned on ccache (firmware #82).
ifeq ($(GO_ARCH),mipsle)
  GO_PKG_TAGS:=noasm
  TARGET_LDFLAGS += -latomic
endif

# Explicit runtime deps (correct OpenWrt syntax)
RDEPENDS:$(PKG_NAME) += libopusfile

define Package/openmanetd
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=OpenMANET Manager
  DEPENDS:=$(GO_ARCH_DEPENDS) +kmod-batman-adv +alfred +libc @IPV6 +libnl-tiny +librt \
		+libopus +libevdev +alsa-lib +kmod-usb-core +kmod-usb-audio \
		+kmod-sound-core +libopusfile +hidapi +libpam \
		+rtl-sdr +airspy-tools +mipsel:libatomic \
		+openmanet-phone-portal
endef

define Package/openmanetd/description
A management application for openmanetd written in Go.
Includes:
- comms: A multicast push-to-talk voice application written in Go using PortAudio, Opus, and evdev.
endef

define Build/Configure
	# Compile Alfred Bindings with the target toolchain and libnl-tiny, the
	# same libraries the alfred package uses. Without them make picks the
	# host compiler and libnl-3, which an SDK build does not have. The
	# CONFIG_ALFRED_* switches must be make arguments, not environment:
	# alfred's Makefile sets "export CONFIG_ALFRED_CAPABILITIES=y", which
	# beats the environment and then demands libcap.
	$(TARGET_CONFIGURE_OPTS) $(MAKE) -C $(PKG_BUILD_DIR)/internal/alfred/alfred \
		LIBNL_NAME="libnl-tiny" LIBNL_GENL_NAME="libnl-tiny" \
		CONFIG_ALFRED_CAPABILITIES=n CONFIG_ALFRED_VIS=n CONFIG_ALFRED_GPSD=n

	$(call GoPackage/Build/Configure,$(1))
	$(call Build/Configure/Default,$(1))
endef

MAKE_FLAGS += \
	LIBNL_NAME="libnl-tiny" \
	LIBNL_GENL_NAME="libnl-tiny" \

define Package/openmanetd/conffiles
/etc/openmanetd/
/etc/config/openmanetd
endef

define Package/openmanetd/install
	# Strip and upx the binary if we're building for mipsel
	# This will compress the binary on mipsel hardware
	if [ "$(GOARCH)" = "mipsle" ]; then \
		upx --lzma --best $(GO_PKG_BUILD_BIN_DIR)/$(PKG_NAME) || true; \
	fi

	$(call GoPackage/Package/Install/Bin,$(1))

	$(INSTALL_DIR) $(1)/etc/openmanetd/
	$(INSTALL_CONF) $(CURDIR)/files/sample_config.yml $(1)/etc/openmanetd/config.yml
	$(INSTALL_DIR) $(1)/etc/config/
	$(INSTALL_CONF) $(CURDIR)/files/openmanetd.config $(1)/etc/config/openmanetd
	$(INSTALL_DIR) $(1)/etc/init.d/
	$(INSTALL_BIN) $(CURDIR)/files/openmanetd.init $(1)/etc/init.d/openmanetd
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) $(CURDIR)/files/95-openmanet-video-options $(1)/etc/uci-defaults/95-openmanet-video-options
	$(INSTALL_DIR) $(1)/etc/sysctl.d/
	$(INSTALL_DATA) $(CURDIR)/files/20-openmanetd-net.conf $(1)/etc/sysctl.d/20-openmanetd-net.conf

	# GHO-80: give configs kept across a sysupgrade the sysupgrade block
	# (releasesRepo ghostnet-labs/firmware) when they have none.
	$(INSTALL_DIR) $(1)/etc/uci-defaults/
	$(INSTALL_BIN) $(CURDIR)/files/openmanetd.uci-defaults $(1)/etc/uci-defaults/90-openmanetd-sysupgrade-repo

	# LuCI: warn on the settings openmanetd owns and may overwrite (GHO-74).
	# The menu.d entry repoints the stock Interfaces and Wireless pages at
	# thin wrappers that load the unmodified luci-mod-network views; it is
	# inert when luci-mod-network is not installed.
	$(INSTALL_DIR) $(1)/www/luci-static/resources/tools/openmanet
	$(INSTALL_DATA) $(CURDIR)/files/luci/htdocs/luci-static/resources/tools/openmanet/managed.js \
		$(1)/www/luci-static/resources/tools/openmanet/managed.js
	$(INSTALL_DIR) $(1)/www/luci-static/resources/view/openmanet
	$(INSTALL_DATA) $(CURDIR)/files/luci/htdocs/luci-static/resources/view/openmanet/managed-interfaces.js \
		$(1)/www/luci-static/resources/view/openmanet/managed-interfaces.js
	$(INSTALL_DATA) $(CURDIR)/files/luci/htdocs/luci-static/resources/view/openmanet/managed-wireless.js \
		$(1)/www/luci-static/resources/view/openmanet/managed-wireless.js
	$(INSTALL_DIR) $(1)/usr/share/luci/menu.d
	$(INSTALL_DATA) $(CURDIR)/files/luci/root/usr/share/luci/menu.d/luci-openmanetd-managed.json \
		$(1)/usr/share/luci/menu.d/luci-openmanetd-managed.json
endef

$(eval $(call GoBinPackage,openmanetd))
$(eval $(call BuildPackage,openmanetd))
