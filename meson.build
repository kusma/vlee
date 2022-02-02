project('vlee', 'cpp', default_options: ['cpp_std=c++11'])

cxx = meson.get_compiler('cpp')

dxvk_proj = subproject('dxvk-native',
  default_options: ['cpp_std=c++11'])
d3d9_dep = dxvk_proj.get_variable('d3d9_dep')

bass_inc = include_directories('include')
bass_lib = cxx.find_library('bass', dirs : [
  meson.current_source_dir() / 'lib',
  meson.current_source_dir() / 'lib' / 'x64'])
bass_dep = declare_dependency(dependencies : bass_lib,
                              include_directories : bass_inc)

subdir('d3dx9')
subdir('src')
