The configuration below on the left represents a current configuration for AWSbilling.  The proposal on the right would serve as an equivalent configuration.  Notable changes:

- The `name` parameter of a module specification is required only if the class name differs from the Python module name.  In cases where it is omitted, the framework will assume the name of the class is the same as the name of the module.
- The `transforms` table does not need to be specified if there are no transforms to be included in the channel.  This is true also for `publishers`.
- For the logic engine:
  - Only one logic engine is allowed per channel.  
  - No `name` or `module` parameter is specified because only the framework's logic engine is used.
  - The name of the key is `logic_engine` where `logic` and `engine` are delimited by an underscore.

<table><tr><td>

### Current configuration
```.jsonnet
{
  sources: {
    BillingInfo: {
      module:  "decisionengine_modules.AWS.sources.BillingInfo",
      name:  "BillingInfo",
      parameters: {
        billing_configuration: "/etc/decisionengine/modules.conf/AccountConstants_my.py",
        dst_dir_for_s3_files: "/var/lib/decisionengine/awsfiles"
      },
      schedule: 3600
    }
  },
  transforms: {},
  logicengines: {
    logicengine1: {
      module: "decisionengine.framework.logicengine.LogicEngine",
      name: "LogicEngine",
      parameters: {
        rules: {},
        facts: {
          jobs_present: "(True)",
          overflow_condition: "(True)",
          overflow_permitted: "(True)"
        }
      }
    }
  },
  publishers: {},
  task_manager: {
    data_TO: 60
  }
}
```
</td><td>

### Proposed configuration
```.jsonnet
{
  sources: {
    BillingInfo: {
      module:  "decisionengine_modules.AWS.sources.BillingInfo",
      # 'name' entry unnecessary
      parameters: {
        billing_configuration: "/etc/decisionengine/modules.conf/AccountConstants_my.py",
        dst_dir_for_s3_files: "/var/lib/decisionengine/awsfiles"
      },
      schedule: 3600
    }
  },
  # 'transforms' entry unnecessary




  logic_engine: {
    rules: {},
    facts: {
      jobs_present: "(True)",
      overflow_condition: "(True)",
      overflow_permitted: "(True)"
    }
  },


  # 'publishers' entry unnecessary
  task_manager: {
    data_TO: 60
  }
}
```
</td></tr></table>