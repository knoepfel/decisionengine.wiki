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
        super().__init__(config)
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

## `@supports_config` decorator

The `@supports_config` decorator is used to specify (via a comma-separated list of `Parameter` objects) which parameters are supported by the module.  A `Parameter` object can be constructed through the call:

```python
Parameter(name       # name of parameter (str) as specified in the configuration dictionary
          [,type]    # type that represents 'name', defaults to 'Unknown' if not provided or type(default) if default is provided
          [,default] # default value if 'name' is not provided in the configuration 
          [,comment] # string that describes the parameter
         )
```

Note that specifying `@supports_config(...)` at this point is used *only* for parameter description (see the `describe` epilog below).  Eventually, it can be used to automatically provide the (potentially default) values for the module configuration.

## `@consumes` decorator

Products to be consumed are specified in a comma-separated list of keyword arguments to the `@consumes` decorator:

```python
@consumes(product_name1=product_type1,
          product_name2=product_type2,
          ...)
```

It is required that the specified `product_type` value aligns with the actual type that is consumed in the  `transform` method--a runtime error will be produced if there is a mismatch.  It is permissible (but not recommended) to specify typing.Any as the type, thus matching any type.

In addition to declaring the consumed products to the framework, the `@consumes` decorator also introduces _product retrievers_ that are responsible for returning the correct product (with the correct type) to the `transform` method.  In the above code, the  `self.food` attribute is a product retriever that, when called, takes a datablock object (`self.food(data_block)`), thus returning the product consistent with the `@consumes(food=Apple)` declaration.

## `@produces` decorator

Products to be produced are specified in a comma-separated list of keyword arguments to the `@produces` decorator:

```python
@produces(product_name1=product_type1,
          product_name2=product_type2,
          ...)
```

It is required that the specified `product_type` value aligns with the actual type that is produced in the  `transform` method--a runtime error will be produced if there is a mismatch.  It is permissible (but not recommended) to specify typing.Any as the type, thus matching any type.

## `describe` epilog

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

### `Source.describe` epilog

If the `Source.describe` epilog is used, additional program options are provided.  For example, consider this source module:

```python
import pandas

from decisionengine.framework.modules import Source
from decisionengine.framework.modules.Source import Parameter


_SAMPLE_CONFIG = {"target_aws_vm_burn_rate": [9.0],
                  "target_aws_bill_burn_rate": [10.0],
                  "target_aws_balance": [1000.0],
                  "target_gce_vm_burn_rate": [9.0],
                  "target_gce_balance": [1000.0]}

@Source.supports_config(Parameter('financial_parameters',
                                  default=_SAMPLE_CONFIG,
                                  comment='specifies the desired burn rates and balances'))
@Source.produces(financial_params=pandas.DataFrame)
class FinancialParameters(Source.Source):

    def __init__(self, config):
        super().__init__(config)
        self.financial_parameters_dict = config.get('financial_parameters')

    # The DataBlock given to the source is t=0                                                                                                                                                                                                
    def acquire(self):
        """                                                                                                                                                                                                                                   
        Read the financial parameters from the config file and                                                                                                                                                                                
        return as a dataframe                                                                                                                                                                                                                 
        """
        return {'financial_parameters': pandas.DataFrame(self.financial_parameters_dict)}



Source.describe(FinancialParameters,
                sample_config=_SAMPLE_CONFIG)
```

When typing `--help`, you will see the `-c <file>` and `-s` program options:

```console
$ python3 FinancialParameters.py --help
usage: FinancialParameters.py [-h] [--describe] [--config-template]
                              [-c <channel config. file>] [-s]

optional arguments:
  -h, --help            show this help message and exit
  --describe            print config. template along with produces and
                        consumes information
  --config-template     print the expected module configuration
  -c <channel config. file>, --acquire-with-config <channel config. file>
                        run the 'acquire' method of the source as configured
                        in the 'sources' block of the full channel
                        configuration
  -s, --acquire-with-sample-config
                        run the 'acquire' method using the default
                        configuration provided by the module
```

If the `sample_config=` argument is not provided to `Source.describe`, then there is no `-s` option.  All sources, however, do gain the `-c` program option.