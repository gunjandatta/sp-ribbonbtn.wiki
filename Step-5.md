### [[Previous Step|Step 4]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonbtn/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Components

```
import { Helper } from "gd-sprest";
```

## Create the Configuration

Utilize the intellisense to help build the configuration. The configuration has the ability to create custom actions against the site collection and/or web. We will create a custom action that will be deployed against the web for this demo.

```
import { Helper } from "gd-sprest";

/**
 * Configuration
 */
export const Configuration = Helper.SPConfig({
    // Custom Action Configuration
    CustomActionCfg: {
        // Target the Web
        Web: [
            {
                Location: "ScriptLink",
                Name: "MyInfo",
                Title: "My Info",
                Description: "Displays a 'My Info' link in the top ribbon row.",
                ScriptSrc: "~site/siteassets/demoRibbon.js"
            }
        ]
    }
});
```

### [[Next Step|Step 6]]