libexecdir = get_option('prefix') / get_option('libexecdir') / 'orbylis-app-services'
datadir = get_option('datadir')
conf = configuration_data()
conf.set('libexecdir', libexecdir)
conf.set('datadir', get_option('prefix') / datadir)
systemunitdir = get_option('prefix') / 'lib' / 'systemd' / 'system'
userunitdir = get_option('prefix') / 'lib' / 'systemd' / 'user'

install_data('bus-proxy', 'app-mount', install_dir: libexecdir, install_mode: 'rwxr-xr-x')
foreach unit : ['orbylis-app-servicesd.service', 'orbylis-app-services-boot.service']
    configure_file(input: unit + '.in', output: unit, configuration: conf, install_dir: systemunitdir)
endforeach
configure_file(input: 'orbylis-app-services-agent.service.in', output: 'orbylis-app-services-agent.service',
               configuration: conf, install_dir: userunitdir)
install_data('org.orbylis.AppSchedules.service', install_dir: datadir / 'dbus-1' / 'services')
install_data('org.orbylis.AppServices.service', 'org.orbylis.AppFeatures.service',
             install_dir: datadir / 'dbus-1' / 'system-services')
install_data('org.orbylis.AppServices.conf', 'orbylis-app-services-directories.conf',
             install_dir: datadir / 'dbus-1' / 'system.d')
install_data('orbylis-app-services-session.conf', install_dir: datadir / 'dbus-1' / 'session.d')
install_data('org.orbylis.appservices.policy', install_dir: datadir / 'polkit-1' / 'actions')
# Buses an app may name in [Devices]
install_data('smbus.ini', 'uinput.ini', install_dir: datadir / 'orbylis-app-services' / 'devices.d')
# What an image offers to apps beyond the plain sandbox. Other packages add files of their own.
install_data('talk.ini', rename: 'orbylis.ini', install_dir: datadir / 'orbylis-app-services' / 'talk.d')
install_data('writable-strata.ini', rename: 'orbylis-strata.ini',
             install_dir: datadir / 'orbylis-app-services' / 'writable.d')
# The public half of the key flatpak-remote signs services with. Without it, nothing is installed.
fs = import('fs')
if fs.exists('keys' / 'orbylis-services.gpg')
    install_data('keys' / 'orbylis-services.gpg', install_dir: datadir / 'orbylis' / 'keys')
endif
# Loaded when the image is built (semodule)
# The daemon's own session bus: it can start Flatpak's authenticator and nothing else
configure_file(input: 'bus.conf.in', output: 'bus.conf', configuration: conf,
    install_dir: datadir / 'orbylis-app-services' / 'bus')
install_data('org.flatpak.Authenticator.Oci.service', install_dir: datadir / 'orbylis-app-services' / 'bus' / 'services')
install_data('orbylis-action.cil', install_dir: datadir / 'orbylis' / 'selinux')
install_data('orbylis-app-services.tmpfiles', rename: 'orbylis-app-services.conf',
             install_dir: get_option('prefix') / 'lib' / 'tmpfiles.d')
