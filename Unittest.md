# Unittest

3 available frameworks

1. unittest
2. pytest - test runner
3. nose

> Use pytest to run test code in unittest format

## What can we unittest?

### Internal args object

### Descriptor files Generator

## Manual run

```sh
pytest --show-capture all -s \
    src/tngsdk/benchmark/tests/test_osm_pdriver \
    -k 'test_cmdlineargs_updating_args_object'

```