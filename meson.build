project('agrep', meson_version: '>=1.3.0', default_options: ['buildtype=release'])

go = find_program('go')
source = meson.project_source_root()
binary = 'agrep'
if host_machine.system() == 'windows'
  binary += '.exe'
endif

tags = []
if get_option('formats')
  tags = ['-tags', 'formats']
endif
flags = get_option('debug') ? [] : ['-trimpath', '-ldflags=-s -w']
build_command = [go, '-C', source, 'build', '-mod=readonly', tags, flags,
                 '-o', meson.project_build_root() / binary, './cmd/agrep']

# Go tracks transitive imports, generated files and embed inputs in its own cache.
custom_target('agrep',
  output: binary,
  command: build_command,
  build_always_stale: true,
  install: true,
  install_dir: get_option('bindir'),
)

test('go', go, args: ['test', '-mod=readonly', tags, './...'],
  workdir: source, timeout: 300)

bash = find_program('bash', required: false)
if bash.found()
  run_target('playground', command: [bash, files('scripts/build-playground.sh'),
                                    meson.project_build_root() / 'playground-site'])
endif
