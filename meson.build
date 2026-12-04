project(
  'pam-config', 'c',
  meson_version: '>=0.61.0',
  default_options: [
    'prefix=/usr',
    'sysconfdir=/etc',
    'buildtype=debugoptimized',
    'b_pie=true',
    'b_lto=true',
    'c_std=gnu11',
    'warning_level=2',
  ],
  license: ['GPL-2.0-only'],
  version: '2.15',
)

prefixdir = get_option('prefix')
if not prefixdir.startswith('/')
        error('Prefix is not absolute: "@0@"'.format(prefixdir))
endif
sysconfdir = join_paths('/', get_option('sysconfdir'))
localedir = join_paths(prefixdir, get_option('localedir'))

cc = meson.get_compiler('c')

add_project_arguments(['-DHAVE_CONFIG_H',
                       '-D_GNU_SOURCE=1',
                       '-DXTSTRINGDEFINES',
                       '-D_FORTIFY_SOURCE=2',
                       '-D_FILE_OFFSET_BITS=64',
                       '-D_TIME_BITS=64'], language : 'c')

possible_cc_flags = [
                  '-fstack-protector-strong',
                  '-funwind-tables',
                  '-fasynchronous-unwind-tables',
                  '-fstack-clash-protection',
                  '-Werror=return-type',
                  '-Wbad-function-cast',
                  '-Wcast-align',
                  '-Wformat-security',
                  '-Wmissing-declarations',
                  '-Wmissing-prototypes',
                  '-Wnested-externs',
                  '-Wshadow',
                  '-Wstrict-prototypes',
                  '-Wundef',
                  ]
add_project_arguments(cc.get_supported_arguments(possible_cc_flags), language : 'c')

conf = configuration_data()

libeconf = dependency('libeconf')

pam_config_c = ['src/pam-config.c', 'src/load_config.c', 'src/write_config.c',
	        'src/load_obsolete_conf.c', 'src/sanity_checks.c',
		'src/pam-module.c', 'src/option_set.c', 'src/single_config.c',
		'src/mod_pam_access.c',
		'src/mod_pam_apparmor.c',
		'src/mod_pam_ccreds.c',
		'src/mod_pam_ck_connector.c',
		'src/mod_pam_config.c',
		'src/mod_pam_cracklib.c',
		'src/mod_pam_cryptpass.c',
		'src/mod_pam_csync.c',
		'src/mod_pam_deny.c',
		'src/mod_pam_ecryptfs.c',
		'src/mod_pam_env.c',
		'src/mod_pam_exec.c',
		'src/mod_pam_faildelay.c',
		'src/mod_pam_fp.c',
		'src/mod_pam_fprint.c',
		'src/mod_pam_fprintd.c',
		'src/mod_pam_fscrypt.c',
		'src/mod_pam_gnome_keyring.c',
		'src/mod_pam_google_authenticator.c',
		'src/mod_pam_group.c',
		'src/mod_pam_himmelblau.c',
		'src/mod_pam_kanidm.c',
		'src/mod_pam_keyinit.c',
		'src/mod_pam_krb5.c',
		'src/mod_pam_kwallet5.c',
		'src/mod_pam_lastlog.c',
		'src/mod_pam_lastlog2.c',
		'src/mod_pam_ldap.c',
		'src/mod_pam_limits.c',
		'src/mod_pam_localuser.c',
		'src/mod_pam_loginuid.c',
		'src/mod_pam_make.c',
		'src/mod_pam_mkhomedir.c',
		'src/mod_pam_mktemp.c',
		'src/mod_pam_mount.c',
		'src/mod_pam_nam.c',
		'src/mod_pam_passwdqc.c',
		'src/mod_pam_pkcs11.c',
		'src/mod_pam_pwcheck.c',
		'src/mod_pam_pwhistory.c',
		'src/mod_pam_pwquality.c',
		'src/mod_pam_selinux.c',
		'src/mod_pam_ssh.c',
		'src/mod_pam_sss.c',
		'src/mod_pam_succeed_if.c',
		'src/mod_pam_systemd.c',
		'src/mod_pam_systemd_home.c',
		'src/mod_pam_thinkfinger.c',
		'src/mod_pam_time.c',
		'src/mod_pam_u2f.c',
		'src/mod_pam_umask.c',
		'src/mod_pam_unix.c',
		'src/mod_pam_unix2.c',
		'src/mod_pam_unix_ng.c',
		'src/mod_pam_winbind.c',
		'src/mod_pam_wtmpdb.c']

pam_config_exe = executable('pam-config',
	       pam_config_c,
	       dependencies: [libeconf],
  	       install: true,
  	       install_dir: get_option('bindir'),
)

conf = configuration_data()
conf.set_quoted('PACKAGE', meson.project_name())
conf.set_quoted('VERSION', meson.project_version())
conf.set_quoted('LOCALEDIR', localedir)
conf.set_quoted('CONFDIR', sysconfdir)

# XXX create a test for this
conf.set('ENABLE_NLS', 1)

config_h = configure_file(
  output : 'config.h',
  configuration : conf)

subdir('po')
subdir('man')
