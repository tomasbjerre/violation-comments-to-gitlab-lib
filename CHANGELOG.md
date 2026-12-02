## 2.0.4 (2026-11-28)

### Dependency updates

- update dependency gradle to v9.9.3 (#44) ([62045](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/62045dc95c01707) renovate[bot])  
- update dependency tools.jackson.core:jackson-databind to v3.3.0 (#43) ([4cc96](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/4cc960003245aae) renovate[bot])  
- update dependency gradle to v9.9.1 (#42) ([08d0c](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/08d0c30383b7dc7) renovate[bot])  
- update dependency gradle to v9.9.0 (#41) ([62546](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/625469a140c30f0) renovate[bot])  
- update dependency se.bjurr.violations:violation-comments-lib to v1.111.3 (#40) ([13cac](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/13cacec3a02f470) renovate[bot])  
- update plugin se.bjurr.gradle.bundle-jar to v2.4.5 (#39) ([110b5](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/110b5936d3342cd) renovate[bot])  
## 2.0.3 (2026-10-24)

### Dependency updates

- update dependency tools.jackson.core:jackson-databind to v3.2.4 (#38) ([4ebba](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/4ebba33d2c352f1) renovate[bot])  
- update dependency gradle to v9.8.2 (#37) ([6a2d2](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/6a2d2ae1ff9fe8c) renovate[bot])  
- update dependency gradle to v9.8.1 (#36) ([f0f60](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f0f60e5c11dc907) renovate[bot])  
- update dependency se.bjurr.violations:violation-comments-lib to v1.111.2 (#34) ([539aa](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/539aa8f487ba2be) renovate[bot])  
## 2.0.2 (2026-10-03)

### Dependency updates

- update plugin se.bjurr.gradle.bundle-jar to v2.4.1 (#33) ([ccc86](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/ccc861de78b4447) renovate[bot])  
## 2.0.0 (2026-09-19)

### Breaking changes

-  drop gitlab4j-api for a first-party client, add draft notes batching ([776e2](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/776e2fd5a24263e) Tomas Bjerre)  

### Features

-  drop gitlab4j-api for a first-party client, add draft notes batching ([776e2](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/776e2fd5a24263e) Tomas Bjerre)  

### Other changes

**Merge pull request #29 from tomasbjerre/feat/drop-gitlab4j-api-first-party-client**

* feat!: drop gitlab4j-api for a first-party client, add draft notes batching 

[d077b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d077bb63d032cab) Tomas Bjerre *2026-09-19 15:09:45*


## 1.93.0 (2026-09-18)

### Features

-  add option to post the general comment as a resolvable thread ([b5c1b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/b5c1bed9d9dcad7) Tomas Bjerre)  

### Other changes

**Merge pull request #26 from tomasbjerre/feat/create-comments-as-resolvable-threads**

* feat: add option to post the general comment as a resolvable thread 

[ce997](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/ce99708aa0884b2) Tomas Bjerre *2026-09-18 08:00:35*

**Merge pull request #25 from tomasbjerre/test/wiremock-integration-tests**

* test: add WireMock integration tests using real GitLab responses 

[c1331](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/c133149d3057d35) Tomas Bjerre *2026-09-18 05:26:38*


## 1.92.0 (2026-09-17)

### Features

-  resolve discussions instead of deleting notes that have them ([aff9d](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/aff9d1862ec0e68) Tomas Bjerre)  

### Dependency updates

- update plugin se.bjurr.gradle.bundle-jar to v2.3.0 (#23) ([e70ea](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e70eac5286dc590) renovate[bot])  
- update dependency se.bjurr.violations:violation-comments-lib to v1.111.0 (#22) ([51197](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/5119715bfb4706c) renovate[bot])  
### Other changes

**Merge pull request #24 from tomasbjerre/feat/resolve-discussions-instead-of-deleting**

* feat: resolve discussions instead of deleting notes that have them 

[0109a](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/0109a0c671de8f8) Tomas Bjerre *2026-09-17 18:52:13*


## 1.91.1 (2026-09-16)

### Bug Fixes

-  make GitLab request/response logging opt-in ([361bd](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/361bd29f30f4ec9) Tomas Bjerre)  

### Other changes

**Merge pull request #21 from tomasbjerre/feature/opt-in-request-response-logging**

* fix: make GitLab request/response logging opt-in 

[f5542](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f554295a383358c) Tomas Bjerre *2026-09-16 19:12:13*

**Superseded by centralized publish-draft-releases.yaml in .github**


[1d2ee](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/1d2eed0083e04c0) Tomas Bjerre *2026-09-14 19:58:48*


## 1.91.0 (2026-09-14)

### Features

-  **ci**  add draft/publish release workflow ([8ae9b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/8ae9bc0fbed3af0) Tomas Bjerre)  

### Dependency updates

- update gradle wrapper to 9.7.1 ([e69d4](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e69d46de6e45cef) Tomas Bjerre)  
### Other changes

**Auto-publish pending draft releases weekly**


[6f620](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/6f620d57159c5b1) Tomas Bjerre *2026-09-14 19:47:45*


## Unreleased ()

## 1.90.2 (2026-09-13)

### Dependency updates

- update dependencies ([18dab](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/18dabfc9feb6246) Tomas Bjerre)  
- update dependencies and gradle-conventions to 2.1.2 ([b1aa3](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/b1aa37e0e4fed0a) Tomas Bjerre)  
- gradle 9 ([b8e29](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/b8e29370732187a) Tomas Bjerre)  
### Other changes

**Fix broken Maven Central badge in README**

* maven-badges.herokuapp.com is down; switch to img.shields.io badge 
* linking to search.maven.org. 
* Co-Authored-By: Claude Sonnet 5 &lt;noreply@anthropic.com&gt; 
* Claude-Session: https://claude.ai/code/session_011PGVf85V1VhJj4oM3rKh7b 

[98f5b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/98f5b8c559badb5) Tomas Bjerre *2026-09-13 08:52:01*


## 1.90.1 (2024-10-05)


## 1.89.0 (2024-03-04)

### Features

-  changing logging when comment fails ([e75dd](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e75dda20adf9d34) Tomas Bjerre)  

## 1.88.0 (2024-03-02)

### Features

-  gitlab4j-api:5.5.0 ([7d3ef](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/7d3ef94ca6fda39) Tomas Bjerre)  

## 1.87.0 (2023-03-11)

### Features

-  replacing Mustache with Handlebars ([80431](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/8043133179e4822) Tomas Bjerre)  

## 1.86.4 (2021-07-05)

### Other changes

**Added parameter for the number of context lines to comment on**


[1aa3b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/1aa3b5408fad51b) Aurelian Teglas *2021-07-04 08:52:36*


## 1.86.3 (2021-07-03)

### Other changes

**Added test cases and fix for large new files**


[57f9a](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/57f9a5871cf09d1) Aurelian Teglas *2021-07-03 11:42:58*

**new build script**


[5a1b9](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/5a1b986a466458e) Tomas Bjerre *2021-04-04 15:31:45*


## 1.86.2 (2021-04-04)

### Other changes

**new build script**


[ba879](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/ba87900e3dec4f6) Tomas Bjerre *2021-04-04 15:05:45*


## 1.86.1 (2021-04-04)

### Other changes

**new build script**


[6073d](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/6073dd3801a570c) Tomas Bjerre *2021-04-04 14:40:37*


## 1.85 (2020-12-14)

### Other changes

**Correctings in patchparsing tomasbjerre/violations-lib#117**


[d1f0f](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d1f0ff9d12a653e) Tomas Bjerre *2020-12-14 15:05:42*

**update violation-comments-lib to 1.104**


[7129c](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/7129ce7db5b8220) Nov1kov *2020-12-11 12:09:44*


## 1.84 (2020-07-05)

## 1.83 (2020-04-28)

### Other changes

**gitlab4j-api 4.12.3 -> 4.14.27 jenkinsci/violation-comments-to-gitlab-plugin#26**


[4cc58](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/4cc5800503269f2) Tomas Bjerre *2020-04-28 17:56:33*


## 1.82 (2020-03-16)

### Other changes

**Avoid multiple WIP in title tomasbjerre/violation-comments-to-gitlab-command-line#4**


[41d15](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/41d154bff313dbd) Tomas Bjerre *2020-03-16 17:16:44*


## 1.81 (2019-10-10)

### Other changes

**1.81-SNAPSHOT**


[056ba](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/056ba95944b0667) Tomas Bjerre *2019-10-09 18:52:17*

**Correcting integration to get diff_refs**

* gitlab4j/gitlab4j-api#391 
* jenkinsci/violation-comments-to-gitlab-plugin#23 

[655f1](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/655f185cebad7dd) Tomas Bjerre *2019-10-09 18:23:59*


## 1.79 (2019-10-08)

### Other changes

**Clearer error message when diffRefs null**


[a2884](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/a288423d68dac60) Tomas Bjerre *2019-10-08 13:43:23*

**Create FUNDING.yml**


[15f43](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/15f4303a5db8fab) Tomas Bjerre *2019-09-28 07:04:09*


## 1.78 (2019-06-16)

### Other changes

**junit**


[d1d54](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d1d54b75517825d) Tomas Bjerre *2019-06-16 16:33:03*


## 1.77 (2019-06-16)

### Other changes

**commentOnlyChangedFiles**


[6c599](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/6c5992b442b2ead) Tomas Bjerre *2019-06-16 07:41:56*

**Gradle 5**


[41188](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/41188ff96a35e6d) Tomas Bjerre *2019-06-12 19:39:14*

**doc**


[47076](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/4707656a41641bb) Tomas Bjerre *2019-06-01 13:20:43*


## 1.76 (2019-04-24)

### Other changes

**Cpplint correction to handle line None**


[dd9e6](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/dd9e6af0fba4b97) Tomas Bjerre *2019-04-24 15:54:15*


## 1.75 (2019-03-31)

### Other changes

**maxNumberOfViolations**


[31e16](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/31e16d15ea3bc3e) Tomas Bjerre *2019-03-31 11:50:23*


## 1.74 (2019-03-31)

### Other changes

**maxNumberOfViolations**


[cfdc1](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/cfdc18aa3bf66c4) Tomas Bjerre *2019-03-31 11:32:29*


## 1.73 (2019-03-31)

### Other changes

**maxNumberOfComments**


[514c4](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/514c44e4604b855) Tomas Bjerre *2019-03-31 11:09:41*


## 1.72 (2019-03-31)

### Other changes

**maxNumberOfComments**


[50f5a](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/50f5a5f39b9b385) Tomas Bjerre *2019-03-31 10:41:47*


## 1.71 (2019-03-31)

### Other changes

**maxNumberOfComments**


[e72ec](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e72ec2dc20aa7d1) Tomas Bjerre *2019-03-31 08:50:27*


## 1.70 (2019-03-30)

### Other changes

**Correcting Sonar severity**


[608ac](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/608ac7bab568fd8) Tomas Bjerre *2019-03-30 06:03:00*


## 1.69 (2019-03-23)

### Other changes

**Sonar Report**


[de81c](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/de81cc0006519f2) Tomas Bjerre *2019-03-23 14:35:50*


## 1.68 (2019-03-13)

### Other changes

**Klocwork line numbersus**


[439c1](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/439c1ee3e4180be) Tomas Bjerre *2019-03-13 19:17:19*


## 1.67 (2019-03-07)

### Other changes

**golangci-lint**


[bbaab](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/bbaab9a97cb68ad) Tomas Bjerre *2019-03-07 15:59:51*


## 1.66 (2019-03-04)

### Other changes

**Correcting logging**


[4914e](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/4914eac090698bc) Tomas Bjerre *2019-03-04 05:08:30*


## 1.65 (2019-03-04)

### Other changes

**Masking credentials**


[37386](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/37386303df674cf) Tomas Bjerre *2019-03-04 04:46:06*

**Getting changes in MR**


[44f0d](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/44f0d0d7a7f7e80) Tomas Bjerre *2019-02-19 19:16:10*


## 1.62 (2019-02-19)

### Other changes

**Trimming strings**


[1e3ba](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/1e3ba1f33f8c73b) Tomas Bjerre *2019-02-19 18:42:41*


## 1.61 (2019-02-19)

### Other changes

**Bumping version, faulty release**


[b6620](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/b6620f12dc2fcd0) Tomas Bjerre *2019-02-19 18:20:30*

**Switching to Gitlab4j-api**

* Waiting for https://github.com/gmessner/gitlab4j-api/issues/291 

[00274](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/002744cca66203b) Tomas Bjerre *2019-02-19 18:15:00*


## 1.59 (2019-01-29)

### Other changes

**MSCPP and IAR**


[d77f7](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d77f7f3f9ccd0a8) Tomas Bjerre *2019-01-29 17:25:24*


## 1.58 (2019-01-14)

### Other changes

**Avoiding faulty slash with CodeNarc**


[abb90](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/abb900e35df310d) Tomas Bjerre *2019-01-14 17:37:15*


## 1.57 (2019-01-09)

### Other changes

**Making CodeNarc respect source directory**


[49da0](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/49da006cc38f8ce) Tomas Bjerre *2019-01-09 19:14:53*


## 1.56 (2019-01-03)

### Other changes

**Correcting AnsibleLint parsing**


[908e1](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/908e13ef04ff2f7) Tomas Bjerre *2019-01-03 17:19:34*


## 1.55 (2018-10-08)

### Other changes

**Avoiding NPE when line not in diff**


[23d32](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/23d3246e099c21e) Tomas Bjerre *2018-10-08 16:16:29*


## 1.54 (2018-10-07)

### Other changes

**Stepping java-gitlab-api**


[e1aa0](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e1aa05c276489ca) Tomas Bjerre *2018-10-07 09:40:00*


## 1.53 (2018-10-07)

### Other changes

**Finding oldLine from diff #3**


[2d251](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/2d251a9b286805d) Tomas Bjerre *2018-10-07 09:21:36*

**Setting newPath and oldPath in discussion #3**


[bd76f](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/bd76fa641a2856c) Tomas Bjerre *2018-10-06 15:35:22*

**query parameter format**


[e36b1](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e36b1f8495bdb5f) Patrizio Bonzani *2018-10-06 12:35:28*

**make parameters query parameters.**


[79819](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/79819367fc02947) Patrizio Bonzani *2018-10-06 12:33:08*

**Adding script to fiddle with DiffNote**


[403f2](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/403f2d5c73e1ade) Tomas Bjerre *2018-10-06 11:48:49*


## 1.52 (2018-10-06)

### Other changes

**Including entire rule in Flake8**


[f6f5b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f6f5b2beb43bb15) Tomas Bjerre *2018-10-06 06:33:00*


## 1.51 (2018-10-05)

### Other changes

**Adjustments on diff comments from PR #7**


[7e19c](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/7e19c6c40cc22fc) Tomas Bjerre *2018-10-05 15:00:30*

**Log exception.**


[2e193](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/2e19300b4c3828b) Patrizio Bonzani *2018-09-17 07:18:43*

**Add variable for creating a comment per violation.**


[4ffe9](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/4ffe92ccffece03) Patrizio Bonzani *2018-09-15 19:07:41*

**Start comment on Diff feature.**


[f272a](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f272aad813da3e8) Patrizio Bonzani *2018-09-15 09:41:15*


## 1.50 (2018-09-23)

### Other changes

**Automating reporters in readme**


[13ec7](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/13ec7f9f91a4fe4) Tomas Bjerre *2018-09-23 12:47:18*


## 1.49 (2018-09-22)

### Other changes

**Avoid java-gitlab-api bug to spam logs with exception**


[5f7fb](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/5f7fbe9f96e56a3) Tomas Bjerre *2018-09-22 16:59:29*


## 1.48 (2018-09-20)

### Other changes

**Correcting Kotlin parsers**


[fabd9](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/fabd97971bdec25) Tomas Bjerre *2018-09-20 23:52:05*


## 1.47 (2018-09-20)

### Other changes

**Kotlin Maven and Gradle parsers**


[83373](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/833737f577431af) Tomas Bjerre *2018-09-20 14:16:49*


## 1.46 (2018-09-18)

### Other changes

**Exception and log level**


[802a7](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/802a77576c8b4ae) Tomas Bjerre *2018-09-18 18:45:39*


## 1.45 (2018-09-18)

### Other changes

**Prettier logging**


[26dd9](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/26dd986c8e6e1f2) Tomas Bjerre *2018-09-18 09:49:45*


## 1.44 (2018-09-18)

### Other changes

**Prettier logging**


[68ff4](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/68ff48b7f2afe8e) Tomas Bjerre *2018-09-18 09:38:50*


## 1.43 (2018-09-18)

### Other changes

**Reducing logging a bit**


[a4578](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/a4578991e984ebe) Tomas Bjerre *2018-09-18 08:28:45*


## 1.42 (2018-09-18)

### Other changes

**Enabling injected logger**


[45262](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/45262f118668b3d) Tomas Bjerre *2018-09-18 08:14:30*


## 1.40 (2018-09-18)

### Other changes

**Enabling injected logger**


[d3559](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d35595df3bf6cdc) Tomas Bjerre *2018-09-18 07:59:31*


## 1.39 (2018-09-17)

### Other changes

**Fix optional rule in YAMLLint**


[f8662](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f86621a7b245d27) Tomas Bjerre *2018-09-17 13:29:29*


## 1.38 (2018-09-15)

### Other changes

**YAMLLint**


[9edcb](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/9edcb09dd05c227) Tomas Bjerre *2018-09-15 07:55:06*


## 1.37 (2018-09-12)

### Other changes

**Correcting CPD parser and adding category to model**


[e6846](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e68460f1e649098) Tomas Bjerre *2018-09-12 20:46:14*

**License #5**


[f7dd7](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f7dd7ba289c50ca) Tomas Bjerre *2018-08-08 05:54:37*


## 1.36 (2018-07-05)

### Other changes

**Using java-gitlab-api from Central**


[56756](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/567561b65f3e037) Tomas Bjerre *2018-07-05 05:12:43*


## 1.35 (2018-07-04)

### Other changes

**GCC, ARM GCC and Doxygen**


[6c40b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/6c40b7d23894190) Tomas Bjerre *2018-07-04 18:16:37*


## 1.34 (2018-07-04)

### Other changes

**Finding default template correct**


[ef140](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/ef140c516fe046d) Tomas Bjerre *2018-07-04 11:46:25*


## 1.33 (2018-07-04)

### Other changes

**Loading message template correctly**


[6fef4](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/6fef4f0a2e2b7f3) Tomas Bjerre *2018-07-04 11:01:52*


## 1.31 (2018-07-04)

### Other changes

**Escaped message and filename**


[3c529](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/3c529460568f513) Tomas Bjerre *2018-07-04 10:15:17*


## 1.30 (2018-07-04)

### Other changes

**Custom template**


[bff12](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/bff1247b8e5b3c5) Tomas Bjerre *2018-07-04 08:49:00*


## 1.29 (2018-04-22)

### Other changes

**Changing mergeRequestId to mergeRequestIid**

* Because it is named wrong in the Java GitLab API Lib! 

[8d6ee](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/8d6ee2f37252769) Tomas Bjerre *2018-04-22 15:55:04*


## 1.28 (2018-02-13)

### Other changes

**Bumping version to fix release**


[3a07b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/3a07b4d05378a21) Tomas Bjerre *2018-02-13 19:17:51*

**PCLint**


[18db0](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/18db0f5453c9df3) Tomas Bjerre *2018-02-13 19:12:30*


## 1.26 (2018-01-14)

### Other changes

**Google error-prone**


[5959b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/5959bb0f9ab6f99) Tomas Bjerre *2018-01-14 11:52:16*


## 1.25 (2017-12-31)

### Other changes

**Relocating to correct Java identifier**


[27212](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/272124233b8f1c8) Tomas Bjerre *2017-12-31 11:55:30*


## 1.23 (2017-12-25)

### Other changes

**Fixing encoding issues**


[8d5e1](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/8d5e1de9fd8baa2) Tomas Bjerre *2017-12-25 19:39:51*

**Cleanup**


[d643c](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d643cf2ece24e87) Tomas Bjerre *2017-12-25 16:10:35*


## 1.22 (2017-12-22)

### Other changes

**Bumping version to fix faulty release**


[95b0b](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/95b0b3dce737600) Tomas Bjerre *2017-12-22 18:55:23*

**Bumping version to fix faulty release**


[2f504](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/2f5043b242c092b) Tomas Bjerre *2017-12-22 17:59:42*


## 1.21 (2017-12-22)

### Other changes

**DocFX parsing JSON with Gson, not ScriptEngine**


[a7573](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/a7573d7b976b5b2) Tomas Bjerre *2017-12-22 12:39:24*


## 1.20 (2017-12-21)

### Other changes

**DocFX**


[63a8d](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/63a8d06d71938ad) Tomas Bjerre *2017-12-21 14:58:33*

**Doc**


[d8ef6](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d8ef6e8cf91cf4d) Tomas Bjerre *2017-12-07 15:56:12*


## 1.19 (2017-12-07)

### Other changes

**Accepting PMD files without ruleset-tag**


[a2599](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/a25994e85f7ca7c) Tomas Bjerre *2017-12-07 15:50:08*

**Refactoring build scripts**


[ca3bc](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/ca3bc7b9752e220) Tomas Bjerre *2017-12-07 15:48:59*


## 1.18 (2017-11-01)

### Other changes

**Latest Gradle**


[60844](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/608449030fbc38e) Tomas Bjerre *2017-11-01 18:30:50*


## 1.17 (2017-11-01)

### Other changes

**Better error message if project cannot be found**


[a6dc4](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/a6dc49de8258dfc) Tomas Bjerre *2017-11-01 17:12:58*

**Doc**


[2647f](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/2647ff89ce281e1) Tomas Bjerre *2017-10-28 20:13:58*


## 1.16 (2017-10-13)

### Other changes

**Resharper WikiUrl**


[87bba](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/87bbaf8debb08bd) Tomas Bjerre *2017-10-13 09:42:13*


## 1.15 (2017-10-09)

### Other changes

**Added handling for empty IssueType Description attributes for Resharper**


[2fb23](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/2fb238752805b33) Tomas Bjerre *2017-10-09 16:41:54*

**Doc**


[f0af2](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f0af2239f66792f) Tomas Bjerre *2017-09-02 20:11:22*


## 1.14 (2017-09-02)

### Other changes

**Adjusting WIP**


[68a40](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/68a405f6ae1e0d7) Tomas Bjerre *2017-09-02 14:41:30*


## 1.13 (2017-09-02)

### Other changes

**java-gitlab-api is throwing Error**


[47f97](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/47f9761410acbea) Tomas Bjerre *2017-09-02 13:48:49*


## 1.12 (2017-09-02)

### Other changes

**Optionally set title to WIP on violations**


[f8043](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f8043a49e21c174) Tomas Bjerre *2017-09-02 09:55:07*


## 1.11 (2017-09-02)

### Other changes

**GitLab API V4**


[71625](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/716256e5ee8ce53) Tomas Bjerre *2017-09-02 09:26:13*


## 1.10 (2017-09-02)

### Other changes

**Keeping comments and adjusting checkstyle**

* Checkstyle now allows empty source attribute. 
* Comments can optionaly be kept and not removed when new comments are added. 
* Will no longer re-create identical comments. 

[afc79](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/afc79c6c0a0b480) Tomas Bjerre *2017-09-02 09:13:30*


## 1.9 (2017-08-11)

### Other changes

**Checking for null in API-calls**


[a3e99](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/a3e997ca6747a24) Tomas Bjerre *2017-08-11 09:59:58*


## 1.8 (2017-07-15)

### Other changes

**Violations-lib 1.29**


[60207](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/602074525a6eb46) Tomas Bjerre *2017-07-15 05:33:49*


## 1.7 (2017-04-21)

### Other changes

**Allow String as projectId**


[9f1ee](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/9f1eede8d6ca169) Tomas Bjerre *2017-04-21 16:57:02*


## 1.6 (2017-04-11)

### Other changes

**URL in Klocwork**


[8fad0](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/8fad02b3d09b0e2) Tomas Bjerre *2017-04-11 18:21:34*


## 1.5 (2017-04-10)

### Other changes

**SbtScalac**


[9f8b6](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/9f8b62d7ae88a65) Tomas Bjerre *2017-04-10 18:23:35*


## 1.4 (2017-03-30)

### Other changes

**Klocwork parser**


[8822e](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/8822ef97464f900) Tomas Bjerre *2017-03-30 17:29:46*


## 1.3 (2017-03-17)

### Other changes

**Reducing logging**


[066f7](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/066f7304adf5514) Tomas Bjerre *2017-03-17 17:31:38*


## 1.2 (2017-03-17)

### Other changes

**Adding filtering util**


[e51ca](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/e51ca8daaf98e6a) Tomas Bjerre *2017-03-17 14:25:36*

**doc**


[d8d85](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/d8d855f7c30f24b) Tomas Bjerre *2017-03-03 15:38:00*


## 1.1 (2017-02-20)

### Other changes

**Removing setCreateSingleFileComments**


[55b33](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/55b33dce223392b) Tomas Bjerre *2017-02-20 18:38:45*


## 1.0 (2017-02-19)

### Other changes

**Initial**


[f8458](https://github.com/tomasbjerre/violation-comments-to-gitlab-lib/commit/f8458f9d2c1fe85) Tomas Bjerre *2017-02-19 20:21:13*


