## 1. Repository 생성
```sh
SvnAdmin create d:\SvnRepos\MyProject
```
## 2. Repository 정보 보기
```sh
SvnLook Info create d:\SvnRepos\MyProject
```
## 3. 현재 Revision 보기
```sh
SvnLook Youngest d:\SvnRepos\MyProject
```
## 4. Repository 백업
```sh
SvnAdmin Dump d:\SvnRepos\MyProject > c:\backup-myproject.rdf
```
## 5. Repository 복구
```sh
SvnAdmin Load d:\SvnRepos\MyProject < c:\backup-myproject.rdf
```
## 6. Service로 실행 ( Ver 1.4.2 이상 지원 )
```sh
c:\Subversion\bin\svnserve.exe --service -r d:\SvnRepos
```