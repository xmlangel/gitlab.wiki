# 백업및 복구
## 백업
기본적으로 백업 경로는 /var/opt/gitlab/backups 이고 예전 파일 삭제는 하지 않는다.

```` 
gitlab-rake gitlab:backup:create
````

## Restore
BACKUP 옵션에 타임스탬프값_날짜_시간을 적어주면 복구가된다.

````
gitlab-rake gitlab:backup:restore BACKUP=1504876331_2017_09_08_9.5.4
````

https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/raketasks/backup_restore.md
 
brew install -v gpg
