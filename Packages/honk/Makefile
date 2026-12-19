#
# honk / luci-app-honk —— 官方预编译包封装
#
# 上游 honk 的源码编译需要 nightly Rust + bpf-linker 生成 eBPF 对象，
# 在 OpenWrt buildroot 里跑非常脆弱；官方 release 提供的是静态链接的
# honk-core 单文件（musl, aarch64），这里直接取官方产物，配套
# daeuniverse 官方的 init 脚本 / uci 配置 / 默认 config.dae 打包，
# 运行行为与 openwrt.daeuniverse.org 上的 honk apk 一致。
#
include $(TOPDIR)/rules.mk

PKG_NAME:=honk
# 注意：apk(v3) 的包版本号里不能出现 '-'，上游 tag 是 v0.1.0-beta.7，
# 这里写成等价的 0.1.0_beta7，下载文件名单独用 HONK_UPSTREAM_VERSION 拼，
# 否则打包阶段会报 "package version is invalid"。
PKG_VERSION:=0.1.0_beta7
PKG_RELEASE:=1
HONK_UPSTREAM_VERSION:=0.1.0-beta.7

PKG_SOURCE:=honk-core-v$(HONK_UPSTREAM_VERSION)-aarch64-unknown-linux-musl-full.tar.gz
PKG_SOURCE_URL:=https://github.com/daeuniverse/honk/releases/download/v$(HONK_UPSTREAM_VERSION)
PKG_HASH:=27f7ec240766f0147f309dcd46393bb8a20c7661140523a202574d89309e398d

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=daeuniverse

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/honk
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=honk eBPF transparent proxy engine (prebuilt honk-core)
  URL:=https://github.com/daeuniverse/honk
  LICENSE:=GPL-3.0-only
  DEPENDS:=+kmod-veth +kmod-sched-core +kmod-sched-bpf +kmod-nft-core \
	+kmod-nft-queue +kmod-nfnetlink-queue +kmod-nf-conntrack \
	+v2ray-geoip +v2ray-geosite
endef

define Package/honk/description
 honk 是基于 eBPF(TC) 的透明代理引擎，honk-core 内置 doona 面板。
 需要内核 BTF（CONFIG_DEBUG_INFO_BTF=y，本仓库的 Config 已开启）。
endef

define Package/honk/conffiles
/etc/config/honk
/etc/honk/config.dae
endef

define Build/Prepare
	@[ -d "$(PKG_BUILD_DIR)" ] || mkdir -p "$(PKG_BUILD_DIR)"
	tar -xzf "$(DL_DIR)/$(PKG_SOURCE)" -C "$(PKG_BUILD_DIR)" --strip-components=1
endef

define Build/Compile
	@true
endef

define Package/honk/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/honk-core $(1)/usr/bin/honk-core
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/honk.init $(1)/etc/init.d/honk
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/honk.config $(1)/etc/config/honk
	$(INSTALL_DIR) $(1)/etc/honk
	$(INSTALL_CONF) ./files/config.dae $(1)/etc/honk/config.dae
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	$(INSTALL_DATA) ./files/honk.keep $(1)/lib/upgrade/keep.d/honk
	$(INSTALL_DIR) $(1)/usr/share/licenses/honk
	$(INSTALL_DATA) ./files/LICENSE $(1)/usr/share/licenses/honk/LICENSE
	$(INSTALL_DIR) $(1)/usr/share/honk
	$(LN) ../v2ray/geoip.dat $(1)/usr/share/honk/geoip.dat
	$(LN) ../v2ray/geosite.dat $(1)/usr/share/honk/geosite.dat
endef

define Package/luci-app-honk
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=LuCI support for honk
  DEPENDS:=+honk +luci-base
  PKGARCH:=all
endef

define Package/luci-app-honk/description
 honk 的 LuCI 入口（服务 -> Honk），含 doona 面板前端与中文语言包。
endef

define Package/luci-app-honk/install
	$(INSTALL_DIR) $(1)/usr/share/luci/menu.d
	$(INSTALL_DATA) ./files/luci/menu.d/luci-app-honk.json $(1)/usr/share/luci/menu.d/
	$(INSTALL_DIR) $(1)/usr/share/rpcd/acl.d
	$(INSTALL_DATA) ./files/luci/acl.d/luci-app-honk.json $(1)/usr/share/rpcd/acl.d/
	$(INSTALL_DIR) $(1)/www/luci-static/resources
	$(CP) ./files/luci/honk $(1)/www/luci-static/resources/
	$(CP) ./files/luci/view $(1)/www/luci-static/resources/
	$(CP) ./files/luci/daeuniverse $(1)/www/luci-static/resources/
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) ./files/luci/daeuniverse-pkg $(1)/usr/libexec/daeuniverse-pkg
	$(INSTALL_DIR) $(1)/usr/lib/lua/luci/i18n
	$(INSTALL_DATA) ./files/luci/daeuniverse.zh-cn.lmo $(1)/usr/lib/lua/luci/i18n/
endef

$(eval $(call BuildPackage,honk))
$(eval $(call BuildPackage,luci-app-honk))