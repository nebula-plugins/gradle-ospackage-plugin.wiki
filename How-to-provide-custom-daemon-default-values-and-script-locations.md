You can specify your custom default values which override values provided by the plugin itself.

Here is an example of DSL to achieve that:

```
 daemonsDefaultDefinition {
                useExtensionDefaults = ${externalDefaults}
                user = 'customuser'
                logCommand = ''
                logDir = ''
                logUser = ''
                runLevels = []
                autoStart = true
                startSequence = 0
                stopSequence = 0
            }