_Introduced in 0.6_

One of the most useful bricks of Webhooked is perhaps this one. Formatting allows you to define the entire format of the data you will send to your storage. Globally or by storage.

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

**NOTE:** You can use one of the two fields. When `templateString` and `templatePath` are both configured, `templateString` takes the priority over `templatePath`

## Variables

Certaines informations sont envoyer lors du rendu du template. Vous trouverez ci-dessous les données envoyés et accessible

| Variable   | Type                                                                                                                                          | Description                                               | Note                                                                       |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------|
| `.Request` | [`*http.Request`](https://pkg.go.dev/net/http#Request)                                                                                        | Request of the received webhook.                          |                                                                            |
| `.Payload` | `string`                                                                                                                                      | Body of the request serialized as string (called Payload) |                                                                            |
| `.Spec`    | [`*config.WebhookSpec`](https://github.com/42Atomys/webhooked/blob/073e41d4ee19d0797a0925365e6e6ceb688809c5/internal/config/structs.go#L29)   | Spec of the current webhook defined in the configuration  | Only the following field(s) are accessible : <br>`Name`, `.EntrypointURL`  |
| `.Storage` | [`*config.StorageSpec`](https://github.com/42Atomys/webhooked/blob/073e41d4ee19d0797a0925365e6e6ceb688809c5/internal/config/structs.go#L76)   | Spec of the current storage defined in the configuration  | Only the following field(s) are accessible :<br>`Type`                     |
| `.Config`  | [`*config.Configuration`](https://github.com/42Atomys/webhooked/blob/073e41d4ee19d0797a0925365e6e6ceb688809c5/internal/config/structs.go#L10) | Global configuration (reflection of your config file)     |                                                                            |

**NOTE** : Sensitive data such as webhook specifications and storage credentials are not accessible to protect your data.

## Functions

_TODO_