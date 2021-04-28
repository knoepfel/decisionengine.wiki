The following code is an example transform module.

```python
from decisionengine.framework.modules import Transform
from decisionengine.framework.modules.Transform import Parameter

@Transform.supports_config(Parameter('metabolism', 
                                     type=float, 
                                     comment='some arbitrary parameter'),
                           Parameter('verbosity', default=0))
@Transform.consumes(food=Apple)
@Transform.produces(energy=Joules)
class EnergyFromFood(Transform.Transform):
    def __init__(self, config):
        self.metabolism = config.get('metabolism')
        self.verbosity = config.get('verbosity', 0)

    def transform(self, data_block):
        # convert function translates from Apple -> Joules
        energy = convert(self.food(data_block),
                         self.metabolism,
                         self.verbosity)
        return {'energy': energy}


Transform.describe(EnergyFromFood)
```

### `@supports_config` decorator

### `@consumes` decorator

### `@produces` decorator

### `describe` epilog

By providing the `Transform.describe(...)` epilog, the module that contains the above code can be invoked as `__main__` with framework-provided program options:

```console
$ python3 EnergyFromFood.py -h
usage: EnergyFromFood.py [-h] [--describe] [--config-template]

optional arguments:
  -h, --help         show this help message and exit
  --describe         print config. template along with produces and consumes
                     information
  --config-template  print the expected module configuration
```

For example, to print a description of the module, one can provide the `--describe` option:

```console
$ python3 EnergyFromFood.py --describe

The following products are consumed:

 - food (type 'Apple')


The following products are produced:

 - energy (type 'Joules')


Supported channel configuration:

  <module_name>: {
    module: 'decisionengine_modules.tests.EnergyFromFood',
    name: 'EnergyFromFood',
    parameters: {
      metabolism: <type 'float'>,
      verbosity: 0,  # default value
    }
  }

where

  metabolism (type 'float') - some arbitrary parameter
  verbosity (type 'int')
```