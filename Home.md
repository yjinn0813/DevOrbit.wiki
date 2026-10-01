DevOrbit의 데이터 흐름과 주요 기능 구현 방식, 그리고 개발 과정에서 해결한 기술적 이슈를 정리한 문서입니다.
<br>
<br>
## Architecture
DevOrbit은 GitHub GraphQL API에서 사용자 데이터를 조회하고, 필요한 데이터를 가공하여 React Dashboard에서 활용합니다.
<br>

![dataflow](https://github.com/yjinn0813/DevOrbit/blob/develop/public/images/diagram.png)

<br>

## Features
1. [Contribution Statistics](https://github.com/yjinn0813/DevOrbit/wiki/Contribution-Statistics)
2. [Repository Activity Record](https://github.com/yjinn0813/DevOrbit/wiki/Repository-Activity-Record)
3. [Tier Level & Score Calculation](https://github.com/yjinn0813/DevOrbit/wiki/Tier-Badge-Levels-and-Score-Calculation)

<br>

## [Troubleshooting](https://github.com/yjinn0813/DevOrbit/wiki/Troubleshooting-Note)
1. GitHub GraphQL API Token Security
2. API Server Refactoring & Response Structure Mismatch
3. GitHub GraphQL API Error Handling

<br>
<br>