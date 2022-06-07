_Introduced in 0.6_

One of the most useful bricks of Webhooked is perhaps this one. Formatting allows you to define the entire format of the data you will send to your storages. Globally or by storage.

> Formatting use internally the [go/template](https://pkg.go.dev/text/template).

**⚠ This is an advanced feature ⚠**

Be careful when using this feature, the slightest error in format can result in DEFINITIVE loss of the collected data. Make sure your template is correct before applying it in production.

## Configuration

You can activate and configure the formatting directly through the configuration file.

Formatting can be configured globally via the path `.specs[].formatting` or per storage via the path `.specs[].storage[].formatting`.

**By default**, if no formatting is present on your storage, Webhooked will take your global configuration. In case no formatting module is activated, the formatting applied is the body of the request (`{{.Payload }}`)

You can configure your formatting in this way:
```yaml
formatting:
  templatePath: /etc/config/webhooked/spec.tpl
  templateString: "{{ .Payload }}"
```

| Path                        | Type   | Description                                                | Default |
|-----------------------------|--------|------------------------------------------------------------|---------|
| `formatting.templatePath`   | string | Path of the template file                                  | `''`    |
| `formatting.templateString` | string | Your template as string directly on the configuration file | `''`    |

## Variables

_TODO_

## Functions

_TODO_