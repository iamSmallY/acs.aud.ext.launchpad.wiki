### UI Sections visibility

There are two ways to set the visibility of a section:
1. For a configurable section, you can directly [set `visible` to `false`](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/webapp/Component.js#L27-L38).
2. Some sections are designed to be always visible, so the `visible` configuration is not added. If you need to hide such a section, You can use [the API of the ui5 framework to hide](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/webapp/Component.js#L47-L53).

### Customize Field Labels

* You can refer the [document](https://help.sap.com/docs/SAP_ASSURANCE_AND_COMPLIANCE_SOFTWARE_-_SAP_AUDIT_MANAGEMENT/b7233f37d82e4b43a787e7f064c5b906/841108e0d3f5458ea1e3ac1965ea51c3.html) to customize field labels.
* But there is a conflict between the local URL of the i18n file and the URL on the cloud, to solve this, you can just use the cloud URL in [Component.js](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/webapp/Component.js#L39-L44) and set a [proxy](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ui5.yaml#L28-L33) for the i18n file for local development.
  * The `/sap/bc/ui5_ui5/sap/ZGRCAUD_EXT/i18n` is the URL to the i18n directory in abap system and the `ext-apps/zaud.audit.initiate.cust/webapp/i18n` is the local directory where i18n is put in.

### View replacements

1. Create the custom view file.
2. Declare which view to be replaced in [Component.js](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/webapp/Component.js#L54-L59).
  * You need to replace whole `*.view.xml` file, you can't only replace a sub-node of it.
  * The `viewName` is project id + the path from webapp folder to the file, split by '.'.

### Controller replacements

1. Create the custom controller file, you can create a new controller or inherit an existing one.
2. Declare which controller to be replaced in [Component.js](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/webapp/Component.js#L60-L62).
  * The naming rule is the same as view.

## References

* [Extending Apps](https://sapui5.hana.ondemand.com/#/topic/a264a9abf98d4caabbf9b027bc1005d8)