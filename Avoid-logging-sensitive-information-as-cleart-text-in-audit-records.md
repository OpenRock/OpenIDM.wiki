OpenIDM provides a "feature" for which sensitive information (as password values) are reported in audit records as clear text (see [OPENIDM-511](https://bugster.forgerock.org/jira/browse/OPENIDM-511) / [OPENIDM-600](https://bugster.forgerock.org/jira/browse/OPENIDM-600) for reference).

In case you are among the ones that are not enjoying this cool feature and have the insane need of not disclosing in any way such sensitive information, you have the chance to disable it.

First of all add the following object to `conf/router.json`:
```json
{
        "pattern" : "^audit/activity$",
        "onRequest" : {
            "type" : "text/javascript",
            "file" : "script/audit-null-security-fields.js"
        },
        "methods" : [
            "create",
            "update"
        ]
}
```

Then create `script/audit-null-security-fields.js`; the following sample will erase `password` and `securityAnswer` values so that they will not appear any more as clear text in audit records (in the `changedFields` column):
```javascript
if (request.content !== undefined && request.content !== null 
    && request.content.message !== undefined && request.content.message !== null) {

    var patchString = request.content.message;
    if (patchString.match("^Patch \\[") && patchString.match("\\]$")) {
        var changes = JSON.parse(patchString.substr(6, patchString.length - 1));
        for (var i = 0; i < changes.length; i++) {
            if (changes[i].field == "/password" 
                || changes[i].field == "/securityAnswer") {

                changes[i].value = "";
            }
        }

        request.content.message = JSON.stringify(changes);
    }
}
```