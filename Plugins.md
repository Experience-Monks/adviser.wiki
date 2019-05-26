Adviser is modular and allows creating plugins, in this wiki page you will find everything you know about implementing a plugin.

## Naming convention
Your plugin name must be named as `adviser-plugin-[name]`, examples:
* adviser-plugin-audit-npm
* adviser-plugin-suspicious-packages

## Structure

### Plugin structure
Adviser is expecting an object with all the defined rules, like:
```
{
  "rules": {
    "min-vulnerabilities-allowed": Rule,
    "skip-vulnerabilities": Rule,
  }
}
```

### Rule structure
To define a rule, you should create a class the inherit from `Adviser.Rule`; once you have the class you can use the rule lifecycle method to implement your rule.

#### Rule lifecycle
