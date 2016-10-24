# Travis CI 入门
## 参考文档

	1. https://travis-ci.org/ 官网
	2. https://docs.travis-ci.com/user/for-beginners 官网入门
	3. http://notes.iissnan.com/2016/publishing-github-pages-with-travis-ci/


## 使用Travis-CI 测试
1. 使用GitHub 帐号登录 https://travis-ci.org/
2. 进入 https://docs.travis-ci.com/user/for-beginners 页面
3. fork https://github.com/plaindocs/travis-broken-example 这个测试项目
4. 进入 https://travis-ci.org/profile 使travis-broken-example 这个项目能够进行Travis CI Build
5. 本地进行git clone
```cmd
$ git clone https://github.com/plaindocs/travis-broken-example.git
```
6. 进行项目
```cmd
$ cd travis-broken-example
```
7. 查看 .travis.yml 文件，此文件告诉Travis CI 如何工作
8. 在NewUser.txt 文件中编辑你的名字，并进行git add commit push 操作去触发Travis CI
```cmd
$ git add .
$ git commit -m "Testing Travis CI"
$ git push
```
9. 查看 https://travis-ci.org/ 可以看到Travis CI 构建失败了
[图片]
10. 修改Test.php 中的代码
```php
$this->assertEquals(1+1,2);
```
11. 进行git add commit push 操作去触发Travis CI
```cmd
$ git add .
$ git commit -m "'Testing Travis CI: fixing the build"
$ git push
```
12. 查看 https://travis-ci.org/ 可以看到Travis CI 构建成功了
[图片]

