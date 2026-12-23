SUBDIRS = dracut factory-reset fallback-fb-setup flatpak-repos journald locale nvidia psi-monitor record-boot-success . tests
EXTRA_DIST = debian .flake8 pytest.ini
CLEANFILES =

AM_CFLAGS = -Wall -Werror

# Install systemd units, generators, preset files, and udev rules
# under $prefix for distcheck
AM_DISTCHECK_CONFIGURE_FLAGS = \
	--with-systemdutildir='$${prefix}/lib/systemd' \
	--with-systemdunitdir='$${prefix}/lib/systemd/system' \
	--with-systemduserunitdir='$${prefix}/lib/systemd/user' \
	--with-systemdgeneratordir='$${prefix}/lib/systemd/system-generators' \
	--with-systemdpresetdir='$${prefix}/lib/systemd/system-preset' \
	--with-udevdir='$${prefix}/lib/udev' \
	--with-modprobedir='$${prefix}/lib/modprobe.d' \
	--with-dbussystemconfigdir='$${prefix}/share/dbus-1/system.d' \
	--with-system-bus-services-dir='$${prefix}/share/dbus-1/system-services' \
	--with-polkitpolicydir='$${prefix}/share/polkit-1/actions' \
	$(NULL)

dist_systemdunit_DATA = \
	eos-config-journal.service \
	eos-firewall-localonly.service \
	eos-firstboot.service \
	eos-fix-flatpak-overrides.service \
	eos-live-boot-overlayfs-setup.service \
	eos-migrate-chrome.service \
	eos-transient-setup.service \
	eos-update-flatpak-repos.service \
	eos-update-system-ca.service \
	set-regdom/watch-regdom.path \
	set-regdom/watch-regdom.service \
	$(NULL)

dist_systemduserunit_DATA = \
	eos-migrate-chrome-profile.path \
	eos-migrate-chrome-profile.service \
	eos-migrate-chromium-profile.service \
	eos-migrate-firefox-profile.service \
	eos-migrate-shotwell.service \
	eos-devbox-assemble.service \
	$(NULL)

dist_systemdgenerator_SCRIPTS = \
	eos-esp-generator \
	eos-live-boot-generator \
	eos-vm-generator \
	$(NULL)

dist_systemdpreset_DATA = \
	50-eos.preset \
	$(NULL)

dist_systemdsystemmanagerconf_DATA = \
	10-eos-oom-policy.conf \
	$(NULL)

dist_systemdusermanagerconf_DATA = \
	10-eos-oom-policy.conf \
	$(NULL)

# Network Manager dispatcher script for the firewall - scripts which
# are a symlink to no-wait.d will be run without blocking/ordering.
# install the script here and make the symlink in install-data-hook
# below
networkscriptdir = $(sysconfdir)/NetworkManager/dispatcher.d
networkscriptnowaitdir = $(networkscriptdir)/no-wait.d
dist_networkscriptnowait_DATA = eos-firewall-localonly-nm

devboxdatadir = $(datadir)/eos-devbox
dist_devboxdata_DATA = distrobox.ini

install-data-hook:
	$(MKDIR_P) '$(DESTDIR)$(networkscriptdir)'
	ln -s 'no-wait.d/eos-firewall-localonly-nm' \
	  '$(DESTDIR)$(networkscriptdir)/eos-firewall-localonly-nm'
	chmod +x '$(DESTDIR)$(networkscriptdir)/eos-firewall-localonly-nm'
	ln -s '$(libexecdir)/50-eos-migrate-chrome' '$(DESTDIR)$(networkscriptdir)/50-eos-migrate-chrome'
	$(MKDIR_P) '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'
	ln -s ../eos-migrate-chrome-profile.path '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'
	ln -s ../eos-migrate-chrome-profile.service '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'
	ln -s ../eos-migrate-chromium-profile.service '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'
	ln -s ../eos-migrate-firefox-profile.service '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'
	ln -s ../eos-migrate-shotwell.service '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'
	ln -s ../eos-devbox-assemble.service '$(DESTDIR)$(systemduserunitdir)/gnome-session.target.wants'

uninstall-hook:
	rm -f '$(DESTDIR)$(networkscriptdir)/eos-firewall-localonly-nm'
	rm -f '$(DESTDIR)$(networkscriptdir)/50-eos-migrate-chrome'

udevrulesdir = $(udevdir)/rules.d
dist_udevrules_DATA = \
	50-disk-bfq.rules \
	50-usb-mouse-wakeup.rules \
	60-suspend-mode.rules \
	61-eos-live-media.rules \
	set-regdom/85-regulatory.rules \
	$(NULL)

dist_sbin_SCRIPTS = \
	eos-config-journal \
	eos-firewall-localonly \
	eos-firstboot \
	eos-live-boot-overlayfs-setup \
	eos-test-mode \
	eos-transient-setup \
	eos-update-flatpak-repos \
	set-regdom/setregdomain \
	$(NULL)

dist_libexec_SCRIPTS = \
	50-eos-migrate-chrome \
	eos-migrate-chrome \
	eos-migrate-chrome-profile \
	eos-migrate-chromium-profile \
	eos-migrate-firefox-profile \
	eos-devbox-assemble \
	$(NULL)

tmpfilesdir = $(prefix)/lib/tmpfiles.d
dist_tmpfiles_DATA = \
	tmpfiles.d/chromium-system-services.conf \
	tmpfiles.d/eos-boot-helper.conf \
	$(NULL)

# systemd-repart definitions, used by the systemd-repart dracut module to
# assign UUIDs to the all-zero-UUID ESP and root partitions of a freshly
# flashed image and to grow the root partition to fill the disk.
repartdir = $(prefix)/lib/repart.d
dist_repart_DATA = \
	repart.d/10-esp.conf \
	repart.d/50-root.conf \
	$(NULL)

com.endlessm.TestMode.policy: com.endlessm.TestMode.policy.in
	$(AM_V_GEN) $(SED) -e 's|[@]sbindir@|$(sbindir)|g' < "$<" > "$@"

polkitpolicy_DATA = \
	com.endlessm.TestMode.policy \
	$(NULL)

CLEANFILES += \
	com.endlessm.TestMode.policy
EXTRA_DIST += \
	com.endlessm.TestMode.policy.in
