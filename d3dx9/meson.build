d3dx9_src = files('effect.c')
d3dx9_lib = shared_library('d3dx9', d3dx9_src, dependencies : [d3d9_dep])
d3dx9_inc = include_directories('.')
d3dx9_dep = declare_dependency(link_with : d3dx9_lib,
  include_directories : d3dx9_inc)
