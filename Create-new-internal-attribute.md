1. Disable the persisted configuration store `vi conf/config.properties`
<br><code>openidm.config.repo.enabled=false</code></br>
1. Go to directory openidm-project/openidm-zip/target/openidm
1. Edit conf/repo.orientdb.json
1. Add new attribute `matricola`
<br><pre><code>
    ...
        "get-managed-users" : "SELECT _openidm_id, userName, mail, givenName, sn, matricola, accountStatus FROM managed_user ORDER BY ${unquoted:orderBy} ${unquoted:orderByDir} SKIP ${unquoted:_pagedResultsOffset} LIMIT ${unquoted:_pageSize}",
        "get-managed-users-filtered" : "SELECT _openidm_id, userName, mail, givenName, sn, matricola, accountStatus FROM managed_user LET $userNameLike = if((${userName} = ''), '%%', '${unquoted:userName}%'), $mailLike = if((${mail} = ''), '%%', '${unquoted:mail}%'), $matricolaLike = if((${matricola} = ''), '%%', $snLike = if((${sn} = ''), '%%', '${unquoted:sn}%'), $givenNameLike = if((${givenName} = ''), '%%', '${unquoted:givenName}%') WHERE  userName LIKE $userNameLike AND mail LIKE $mailLike AND mail LIKE $mailLike AND sn LIKE $snLike AND givenName LIKE $givenNameLike AND (accountStatus = ${accountStatus} OR ${accountStatus} = '') ORDER BY ${unquoted:orderBy} ${unquoted:orderByDir} SKIP ${unquoted:_pagedResultsOffset} LIMIT ${unquoted:_pageSize}",
        "get-managed-users-count" : "SELECT COUNT(*) AS total FROM managed_user",
        "get-managed-users-filtered-count" : "SELECT COUNT(*) AS total FROM managed_user LET $userNameLike = if((${userName} = ''), '%%', '${unquoted:userName}%'), $mailLike = if((${mail} = ''), '%%', '${unquoted:mail}%'), $matricolaLike = if((${matricola} = ''), '%%', $snLike = if((${sn} = ''), '%%', '${unquoted:sn}%'),  $matricolaLike = if((${matricola} = ''), '%%', $givenNameLike = if((${givenName} = ''), '%%', '${unquoted:givenName}%') WHERE  userName LIKE $userNameLike AND mail LIKE $mailLike AND matricola LIKE $matricolaLike AND mail LIKE $mailLike AND sn LIKE $snLike AND givenName LIKE $givenNameLike AND (accountStatus = ${accountStatus} OR ${accountStatus} = '')"
    },
            ...
            "managed_user" : {
                "index" : [
                    {
                        "propertyName" : "_openidm_id",
                        "propertyType" : "string",
                        "indexType" : "unique"
                    },
                    {
                        "propertyName" : "userName",
                        "propertyType" : "string",
                        "indexType" : "unique"
                    },
                    {
                        "propertyName" : "givenName",
                        "propertyType" : "string",
                        "indexType" : "notunique"
                    },
                    {
                        "propertyName" : "matricola",
                        "propertyType" : "string",
                        "indexType" : "notunique"
                    },
                    {
                        "propertyName" : "sn",
                        "propertyType" : "string",
                        "indexType" : "notunique"
                    },
                    {
                        "propertyName" : "mail",
                        "propertyType" : "string",
                        "indexType" : "notunique"
                    },
                    {
                        "propertyName" : "accountStatus",
                        "propertyType" : "string",
                        "indexType" : "notunique"
                    }
        ...
    }
}
</code></pre></br>
1. Create new folder `mkdir ui/extension/templates/admin` and `mkdir ui/extension/templates/user`
1. Copy user interface files into `ui/extension/templates/admin/` and add `matricola` to html files
<br><pre><code>
cp ui/default/enduser/public/templates/admin/AdminUserProfileTemplate.html ui/extension/templates/admin/
</code></pre></br>
<br><pre><code>
cp ui/default/enduser/public/templates/admin/AdminUserRegistrationTemplate.html ui/extension/templates/admin/    UsersTemplate.html
</code></pre></br>
<br><pre><code>
cp ui/default/enduser/public/templates/admin/UsersTemplate.html ui/extension/templates/admin/    
</code></pre></br>
<br><pre><code>
cp ui/default/enduser/public/templates/user/UserProfileTemplate.html ui/extension/templates/user/
</code></pre></br>
1. Copy locales file configuration
<br><pre><code>
cp -r ui/default/enduser/public/locales/en ui/extension/locales/
</code></pre></br>
<br><pre><code>
 "user" : {
            "user" : "User",
            ...
            "matricola" : "Matricola",
            ...
            "familyName" : "Last Name",
            ...
}
</code></pre></br>