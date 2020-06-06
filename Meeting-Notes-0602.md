## 1. 구조 (안) 
* **Organization**: Cloud Native Infrastructure 관련 오픈소스 기술들을 호스팅 
* **Projects**: 서로 연계가 가능한 오픈소스SW 프로젝트, Organization 산하에 여러개가 존재할 수 있음

### 1-1. Organization: HANUIT (가칭) 
* Cloud Native 인프라, Cloud Computing 분야 오픈소스SW 프로젝트
* SKT와 OSC가 공동런칭하고, 누구나 참여할 수 있는 프로젝트
* 초기에 참여가 가능한 회사들 소싱해서 멤버로 넣기 필요 
* NIPA등과 협력하여 초기 홍보를 효과적으로 할 수 있도록 함 
* Cast.era와 연계하여 글로벌 Name Recognition을 받는 것도 기획 
* 고려대학교와의 협력을 이 프로젝트와 연계하여 진행 가능한지 고려해봄  
   * 클라우드 기술 수업, 프로젝트 참여 (Libera) 
* HANUIT 산하 프로젝트 : 초기는 2~3개의 프로젝트로 시작하여, 점차적으로 참여회사와 프로젝트를 넓혀감 

### 1-2. Projects 
Project (stable한 프로젝트)와 Incubation Project (PoC레벨)로 나누어 운영 

#### TACOPLAY (Transform-Able Cloud Orchestrator)  

#### DECAPOD (DEClarative APplication Orchestration & Delivery) 
* Incubation Project (얼마전 소개했던 KAHO의 공식 프로젝트명) 
   * Kustomize + Helm Operator + Argo Workflow 기반의 Declarative Application 배포 기술 
   * Kubernetes상에서 Infrastructure 혹은 PaaS 서비스 구성을 위해 필요한 Add-on Tools를 배포하는데 사용 
   * Airship Armada를 대체하는 기술로 사용 예정 
* 명칭유래
   * decapoda, decapods : 갑각류의 한 목인 십각목 (deca: ten + pod: leg)
   * 증기기관차의 Wheel Arrangement 형태중 하나 (two leading wheels + 10 powered wheels)
   * Futurerama의 외계인 종족, decapodian
   * ARGO (문어의 일종)처럼, 어플리케이션을 다수의 잘 배열된 형태로 패키징/배포할 수 있는 의미로 사용

#### Libera (from 고려대학교) 
* https://github.com/os-libera/Libera
