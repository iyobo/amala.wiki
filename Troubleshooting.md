# Troubleshooting

## Why does Amala not work/validate inputs with ESBuild?
ESBuild is fast, but it does not fully support decorators.
That is a problem, as Amala is based on decorators.

It is recommended that you either use either tsc, webpack (like NestJS does) or some ESBuild extension that somehow works with tsc to compile your amala typescript projects.

## I am trying to use Amala in NX and I cannot use validation
See previous note about ESBuild. Be sure you are not using esbuild to serve/build applications in your package's project.json.