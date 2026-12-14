include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-hinet-multidial
PKG_VERSION:=1.5.3
PKG_RELEASE:=1
PKG_LICENSE:=MIT
PKG_MAINTAINER:=Jack

LUCI_TITLE:=HiNet staggered PPPoE multi-dial controller with per-session WireGuard egress
LUCI_DEPENDS:=+luci-base +ppp +ppp-mod-pppoe +kmod-wireguard +wireguard-tools +qrencode +firewall4
LUCI_PKGARCH:=all

# Account, password and WireGuard keys live here: opkg must never overwrite a
# user-modified copy on upgrade, nor delete it on removal.
define Package/luci-app-hinet-multidial/conffiles
/etc/config/hinet_multidial
endef

# OpenWrt wraps this as prerm-pkg; default_prerm still stops the service.
define Package/luci-app-hinet-multidial/prerm
#!/bin/sh
[ -z "$${IPKG_INSTROOT}" ] || exit 0
. /usr/share/hinet-multidial/lib.sh
hmd_pkg_cleanup
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
