### Create a new app using zaud.audit.initiate.cust as a template in ext-apps folder
1. Enter your component name in [ui5.yaml metadata.name](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/ui5.yaml#L3)
2. Enter your component name in [package.json name](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/package.json#L2)
3. Enter your component name in [Component.js](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/webapp/Component.js#L14)

### Extend apps according to your requirement
- [SAP Audit Management extensibility guideline](https://help.sap.com/viewer/b7233f37d82e4b43a787e7f064c5b906/1.5.0.0/en-US)
- [Extending UI5 Apps](https://sapui5.hana.ondemand.com/#/topic/a264a9abf98d4caabbf9b027bc1005d8)

### Add custom app as a tile in webapp/index.html
- Add [tile configuration](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/webapp/index.html#L919-L925) 
    ```js
    applications: {
        "AuditEngagement-initiate": {
            additionalInformation: "SAPUI5.Component=zaud.your.component.name",
            applicationType: "URL",
            url: "/ext-resources/zaud.your.component.name/webapp/",
            description: "<Your App Description>",
            title: "<Your App title>"
        }
    }
    ```
### Deploy App to netweaver system
- Check the prerequisite for [ui5-task-nwabap-deployer](https://www.npmjs.com/package/ui5-task-nwabap-deployer)
- Adjust [ui5.yaml](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/ui5.yaml#L17-L33) for the backend BSP configuration
    ```yaml
    builder:
        customTasks:
        - name: ui5-task-nwabap-deployer
            afterTask: generateVersionInfo
            configuration: 
            resources:
                pattern: "**/*.*"
            connection:
                useStrictSSL: false
            ui5:
                language: EN
                package: <Your Package>
                bspContainer: <Your BSP App>
                bspContainerText: <Your BSP Description>
                createTransport: false
                transportText: 
                transportUseLocked: true
    ```
- Create a [.env](https://github.com/iamSmallY/acs.aud.ext.launchpad/blob/a52947020319b6dad374f4606e380c91f8f95add/ext-apps/zaud.audit.initiate.cust/.env) file in root folder of the custom project. Adjust the parameter according to your setup.
    ```properties
    UI5_TASK_NWABAP_DEPLOYER__SERVER=<https://your.backend.host>
    UI5_TASK_NWABAP_DEPLOYER__CLIENT=100
    UI5_TASK_NWABAP_DEPLOYER__TESTMODE=false
    UI5_TASK_NWABAP_DEPLOYER__USER=<User Name>
    UI5_TASK_NWABAP_DEPLOYER__PASSWORD=<Password>
    UI5_TASK_NWABAP_DEPLOYER__TRANSPORTNO=
    ```
- Execute command to build and deploy
    ```sh
    npm run build
    ```