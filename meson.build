project(
  'slim',
  'cpp',
  license: 'GPL-2',
  version: '1.4.1',
  meson_version: '>=1.1',
)

cxx = meson.get_compiler('cpp')

#! ---
#! --- check options
#! ---
slim_prefix = get_option('prefix')

slim_sysconfdir = get_option('sysconfdir')
   slim_datadir = get_option('datadir')
    slim_libdir = get_option('libdir')
    slim_bindir = get_option('bindir')

# absolute libdir path for install_rpath
fs = import('fs')
slim_libdir_absolute = slim_libdir
if not fs.is_absolute(slim_libdir)
  slim_libdir_absolute = slim_prefix / slim_libdir
endif

enable_pam = get_option('pam')
enable_slimlock = get_option('slimlock')

if enable_slimlock and not enable_pam
  error('building slimlock requires PAM support')
endif




#! ---
#! --- check dependencies
#! ---
null_dep = dependency('', required: false)

freetype_dep = dependency('freetype2', required: true)
jpeg_dep = dependency('libjpeg', required: true)
png_dep = dependency('libpng', required: true)
thread_dep = dependency('threads')
xft_dep = dependency('xft', required: true)
x11_dep = dependency('x11', required: true)
xmu_dep = dependency('xmu', required: true)
xproto_dep = dependency('xproto', required: true)
xrandr_dep = dependency('xrandr', required: true)

#! ---
#! trying to find libxcrypt via pkg-config
crypt_dep = dependency('libcrypt', required : false)
if not crypt_dep.found()
  #! not found, searching for the library
  crypt_dep = cxx.find_library('crypt', required : false)
endif

#! is crypt function available ? (through external library or libc)
if not cxx.has_function('crypt', dependencies : crypt_dep)
  error('crypt() cannot be found. Please install libxcrypt-dev.')
endif

if not crypt_dep.found()
  crypt_dep = null_dep
endif
#! ---


if enable_slimlock
  xext_dep = dependency('xext', required: true)
endif

pam_dep = null_dep
if enable_pam
  pam_dep = dependency('pam', required: true)
endif

#! absolute path for config.h
slim_sysconfdir_absolute = slim_sysconfdir
if not fs.is_absolute(slim_sysconfdir)
  slim_sysconfdir_absolute = slim_prefix / slim_sysconfdir
endif

#! absolute path for config.h
slim_datadir_absolute = slim_datadir
if not fs.is_absolute(slim_datadir)
  slim_datadir_absolute = slim_prefix / slim_datadir
endif

#! ---
#! --- generate config.h
#! ---
define_string_array = [
  ['APPNAME', meson.project_name()],
  ['PACKAGE_URL', 'https://framagit.org/netfab/slim'],
  ['VERSION', meson.project_version()],
  ['SYSCONFDIR', slim_sysconfdir_absolute],
  ['PKGDATADIR', slim_datadir_absolute / meson.project_name()],
]

define_flag_array = []
if host_machine.system() in ['freebsd', 'openbsd', 'netbsd']
  define_flag_array += [
    ['NEEDS_BASENAME', true]
  ]
else
  define_flag_array += [
    ['HAVE_SHADOW', true]
  ]
endif

config_h = configuration_data()

foreach define: define_string_array
  config_h.set_quoted(define[0], define[1])
endforeach

foreach define: define_flag_array
  config_h.set10(define[0], define[1])
endforeach

configure_file(
  output : 'config.h',
  configuration : config_h
)



#! ---
#! ---
#! ---

build_inc = include_directories('.')
inc = include_directories('src')



#! ---
#! --- libslim library
#! ---
libslim_dir = 'src' / 'lib' / 'libSLiM'
libslim_sources = []

foreach filename : [
  'cfg.cpp',
  'cfg.h',
  'image.cpp',
  'image.h',
  'log.cpp',
  'log.h',
  'panel.cpp',
  'panel.h',
  'util.cpp',
  'util.h',
]
  libslim_sources += libslim_dir / filename
endforeach

if enable_pam
  foreach filename : [
    'PAM.cpp',
    'PAM.h',
  ]
    libslim_sources += libslim_dir / filename
  endforeach
endif

libslim_sources = files(libslim_sources)

libslim_lib = library(
  'slim',
  libslim_sources,
  include_directories : [build_inc, inc],
  dependencies : [
    # missing ck FIXME
    freetype_dep,
    jpeg_dep,
    pam_dep,
    png_dep,
    xft_dep,
    x11_dep,
    xmu_dep,
    xrandr_dep
  ],
  version : meson.project_version(),
  soversion : '0',
  install : true,
)

libslim_lib_dep = declare_dependency(
  link_with : libslim_lib,
  dependencies : [
    # missing ck FIXME
    pam_dep,
    xft_dep,
    xmu_dep,
    x11_dep,
  ],
)



#! ---
#! --- slimlock binary
#! ---
if enable_slimlock
  slimlock_sources = files('src' / 'bin' / 'SLiMLock' / 'slimlock.cpp') 

  executable(
    'slimlock',
    slimlock_sources,
    include_directories : [build_inc, inc],
    dependencies : [
      pam_dep,
      xext_dep,
      x11_dep,
      libslim_lib_dep,
    ],
    install : true,
    install_dir : slim_bindir,
    install_rpath : slim_libdir_absolute
  )
endif



#! ---
#! --- slim binary
#! ---
slim_dir = 'src' / 'bin' / 'SLiM'
slim_sources = []

# missing ck FIXME
foreach filename : [
  'main.cpp',
  'app.cpp',
  'app.h',
  'numlock.cpp',
  'numlock.h',
  'switchuser.cpp',
  'switchuser.h',
]
  slim_sources += slim_dir / filename
endforeach

slim_sources = files(slim_sources)

executable(
  'slim',
  slim_sources,
  include_directories : [build_inc, inc],
  dependencies : [
    crypt_dep,
    pam_dep,
    x11_dep,
    xmu_dep,
    xproto_dep,
    libslim_lib_dep,
  ],
  install : true,
  install_dir : slim_bindir,
  install_rpath : slim_libdir_absolute
)


#! ---
#! --- slim configuration file installation
#! ---
install_data(
  ['data' / 'conf' / 'slim.conf'],
  install_dir : slim_sysconfdir
)

#! ---
#! --- systemd unit file installation
#! ---
if host_machine.system() in ['linux']
  slim_systemddir = get_option('systemddir')
  systemd_unit_dir = ''

  if slim_systemddir == ''
    systemd_dep = dependency('systemd', required: false)
    if systemd_dep.found()
      systemd_unit_dir = systemd_dep.get_variable(pkgconfig: 'systemdsystemunitdir')
    endif
  else
    systemd_unit_dir = slim_systemddir
  endif

  if systemd_unit_dir == ''
    message('systemd unit file will not be installed (systemd not found and systemddir meson option not provided)')
  else
    install_data(
      ['data' / 'systemd' / 'slim.service'],
      install_dir : systemd_unit_dir
    )
  endif
endif

themes_dir = 'data' / 'themes'

foreach theme : [
  'default',
  'original',
]
  install_data(
    [
      themes_dir / theme / 'panel.png',
      themes_dir / theme / 'background.jpg',
      themes_dir / theme / 'slim.theme',
    ],
    install_dir : slim_datadir / meson.project_name() / 'themes' / theme
  )
endforeach

install_data(
  [
    'doc' / 'man' / 'slim.1',
    'doc' / 'man' / 'slimlock.1'
  ],
  install_dir : slim_datadir / 'man' / 'man1'
)

#! ---
#! --- summary
#! ---
summary(
  {
    'build type': get_option('buildtype'),
  },
  section: 'Configuration',
)

summary(
  {
     'prefix': slim_prefix,
     'sysconfdir': slim_sysconfdir,
     'bindir': slim_bindir,
     'libdir': slim_libdir,
    'datadir': slim_datadir,
      'RPATH': slim_libdir_absolute,
  },
  section: 'Paths',
)

summary(
  {
      'slimlock': enable_slimlock,
      'P.A.M.': enable_pam,
  },
  section: 'Options',
  bool_yn: true
)

