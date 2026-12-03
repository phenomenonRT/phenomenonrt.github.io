Полезное для людей

### Как сохранить ключ ssh в Windows 
Меняем mynameserver MY-SERVER-IP
```
$h="MY-NAME-SERVER"; $ip="MY-SERVER-IP"; $u="root"; $d="$env:USERPROFILE\.ssh"; mkdir -Force $d | Out-Null; if (!(Test-Path "$d\id_rsa")) { ssh-keygen -t rsa -b 4096 -f "$d\id_rsa" -N '""' }; Add-Content -Path "$d\config" -Value "`nHost $h`n    HostName $ip`n    User $u`n    IdentityFile ~/.ssh/id_rsa" -Encoding ASCII; type "$d\id_rsa.pub" | ssh $h "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### Как удалить ключ ssh
```
ssh MY-NAME-SERVER "rm -f ~/.ssh/authorized_keys"

```
