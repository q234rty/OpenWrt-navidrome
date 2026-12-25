include $(TOPDIR)/rules.mk

PKG_NAME:=navidrome
PKG_VERSION:=0.66.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/navidrome/navidrome/archive/refs/tags/v$(PKG_VERSION).tar.gz?
PKG_HASH:=d309a27808e596e8f1b5ac166a7052c34fe952a5afe75a01b1d3010b002afcee
PKG_GIT_SHA:=759695ae53a36c004b48eb7ba3ddc2b87765c092

PKG_LICENSE:=GPL-3.0-only
PKG_MAINTAINER:=q234 rty <q23456yuiop@gmail.com>

PKG_BUILD_DEPENDS:=golang1.27/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

PKG_BUILD_VERSION:=v$(PKG_VERSION)
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

GO_PKG:=github.com/navidrome/navidrome
GO_PKG_BUILD_PKG:=github.com/navidrome/navidrome
GO_PKG_LDFLAGS_X:=$(GO_PKG)/consts.gitTag=$(PKG_BUILD_VERSION) $(GO_PKG)/consts.gitSha=$(PKG_GIT_SHA)
GO_PKG_TAGS:=netgo,sqlite_fts5,libsqlite3
GO_PKG_INSTALL_BIN_PATH:=/usr/bin

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

UI_TARBALL=$(PKG_NAME)-$(PKG_VERSION)-ui-build.tar.gz
define Download/ui_files
  FILE:=$(UI_TARBALL)
  URL_FILE:=build.tar.gz
  URL:=https://github.com/q234rty/navidrome/releases/download/v$(PKG_VERSION)
  HASH:=ccb6a716b8fc197ebc13f8181463d4255171308792a23cdf375406dae1781b34
endef

$(eval $(call Download,ui_files))
define Package/navidrome
  SECTION:=multimedia
  CATEGORY:=Multimedia
  SUBMENU:=Streaming
  TITLE:=A web-based music collection server and streamer
  URL:=https://www.navidrome.org
  DEPENDS:=$(GO_ARCH_DEPENDS) +libsqlite3 +@SQLITE3_FTS5 +@SQLITE3_DYNAMIC_EXTENSIONS +taglib +ffmpeg +zlib +ca-bundle +zoneinfo-all
  USERID:=navidrome=4533:navidrome=4533
endef

define Package/navidrome/description
  A web-based music collection server and streamer.
endef

define Package/navidrome/conffiles
/etc/navidrome/navidrome.toml
endef

define Package/navidrome/install
	$(call GoPackage/Package/Install/Bin,$(1))
	$(INSTALL_DIR) $(1)/etc/init.d $(1)/etc/navidrome
	$(INSTALL_BIN) ./files/navidrome $(1)/etc/init.d/navidrome
	$(INSTALL_CONF) ./files/config.toml $(1)/etc/navidrome/navidrome.toml
endef

define Build/Prepare
	$(call Build/Prepare/Default)
	rm -rf $(PKG_BUILD_DIR)/ui/build
	mkdir -p $(PKG_BUILD_DIR)/ui/build
	$(TAR) -xzf "$(DL_DIR)/$(UI_TARBALL)" -C $(PKG_BUILD_DIR)/ui/build
endef

$(eval $(call GoBinPackage,navidrome))
$(eval $(call BuildPackage,navidrome))
