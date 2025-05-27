- [🎯 Problem-Solving 🎯](#🎯-problem-solving-🎯)
- [[구현]](#구현)
- [[개념학습] JDK 종류 및 선택 기준](#개념학습-jdk-종류-및-선택-기준)
  - [히스토리](#히스토리)
  - [JDK 표준](#JDK-표준)
  - [프로젝트에 맞는 JDK 선택](#프로젝트에-맞는-JDK-선택)
  - [주의사항](#주의사항)
- [[개념학습] 상업적 지원(Commercial Support)](#개념학습-상업적-지원commercial-support)
  - [히스토리](#히스토리-1)
  - [비용](#비용)
  - [어떤 프로젝트에서 사용?](#어떤-프로젝트에서-사용-1)
  - [주의사항](#주의사항-1)

# **🎯 Problem-Solving 🎯**

## AWS EC2 환경, Java 런타임(JDK) 선택

**SITUATION**  
`기술적 목표` | AWS EC2에 배포할 개인 프로젝트의 Java 런타임(JDK) 선택  
`비즈니스적 목표` | 비용 효율적이고, 안정적이며, 장기적으로 유지보수 가능한 환경 구축

**PROBLEM**  
AWS EC2에 올릴 Java 프로젝트에서 어떤 JDK(Oracle JDK, OpenJDK, Amazon Corretto 등)를 선택해야 할지 고민  
- 호환성, AWS와의 최적화, 비용, 보안 패치 등 다양한 요소 고려 필요 (상업적 지원 필요 ) 
- 로컬 개발 환경과 서버 환경의 JDK 버전/종류 일치 여부도 중요

**SOLUTION**  
`해결방법` | 대표적인 JDK(Oracle JDK, OpenJDK, Amazon Corretto, Temurin 등)와 각 버전(LTS/비LTS)의 특징, 장단점, 적절한 유즈케이스 비교  
`대안` |  
- Amazon Corretto: AWS에서 공식 지원, 무료, LTS, AWS 최적화  
- OpenJDK: 오픈소스, 무료, 표준 Java, 다양한 벤더에서 제공  

`해당 해결방법 선택이유 + 프로젝트 특징` |    
- 개인 프로젝트, 비용 부담 없음, AWS EC2에서 운영  
- AWS와의 최적화, 장기 지원, 무료라는 점에서 Amazon Corretto LTS(17/21)
- 단, OpenJDK도 표준 준수, 버전만 맞추면 로컬/서버 모두 문제 없음

**LEARNED**  
- JDK 표준을 따른다면, 같은 버전에서 벤더가 달라도 호환성 문제 없음  
- AWS 환경에서는 Corretto가 관리/지원 측면에서 유리  
- 오픈소스만 고집하거나, 커뮤니티 지원을 원하면 OpenJDK도 충분히 사용 가능

<br><br>

# **[구현]**
- 로컬/EC2 개발 환경: Amazon Corretto 17 LTS 설치  
  - 배포 환경 JDK 버전 일치 필수
- 로컬 개발 환경: Apple M2 칩(64비트 ARM(aarch64))


<br><br><br><br>

# **[개념학습] JDK 종류 및 선택 기준**
## 히스토리
- Java는 오라클이 공식적으로 Oracle JDK를 배포  
- 오픈소스화 이후 OpenJDK가 표준 구현체로 자리잡음  
- AWS, Azul 등 다양한 벤더가 OpenJDK 기반 배포판 제공

## JDK 표준
| JDK 종류 | 표준 준수 | 지원/관리 주체 | 라이선스/비용 | 특징 및 장점 |
|--------------------|-----------|---------------------|-------------------|-------------------------------------|
| Oracle JDK | O | Oracle(오라클) | 유료(11버전~) | 상업적 지원, 기업용, 안정성 |
| Azul Zulu | O | Azul Systems | 무료/유료(상업지원)| 상업적 지원 옵션, 다양한 플랫폼 지원 |
| OpenJDK | O | 커뮤니티/여러 벤더 | 무료, 오픈소스 | 표준 구현, 다양한 벤더, 유연성 |
| Amazon Corretto| O | AWS(아마존) | 무료 | AWS 최적화, LTS, 빠른 보안 패치 |
| Temurin | O | Adoptium 커뮤니티 | 무료 | 커뮤니티 주도, 다양한 OS 지원 |


## 프로젝트에 맞는 JDK 선택
  - 기업/상업: Oracle JDK, Corretto, Zulu  
  - 오픈소스/개인: Corretto, OpenJDK, Temurin  
  - AWS 환경: Corretto  
  - 다양한 OS/플랫폼: Temurin

## 주의사항
- 로컬과 배포서버의 JDK 버전 반드시 일치  
- LTS(Long Term Support) 버전 사용 권장(17, 21 등)  
- 상업적 지원 필요시 벤더 선택 신중  
- AWS EC2에서는 Corretto가 설치/관리 편리

<br><br><br><br>

# **[개념학습] 상업적 지원(Commercial Support)**

## 히스토리
- 오픈소스 널리 보급 -> 기업들은 무료 소프트웨어의 안정적 운영과 장애 대응에 대한 필요성을 느낌
- 이에 따라 소프트웨어 벤더(Oracle, Red Hat, Azul 등)는 유료로 상업적 지원 서비스를 제공
- Java JDK의 경우, Oracle JDK는 11버전 이후 상업적 지원이 유료화됨

- 상업적 지원은 단순 소프트웨어 배포가 아니라,  
  **보안 패치, 버그 수정, 기술 지원, 장기 지원(LTS), 컨설팅, 법적 보호** 등 다양한 서비스로 구성

## 비용
- **상업적 지원 JDK**
  - **Oracle JDK**: 서버 1대당 월 $25 | [Oracle 공식 가격표](https://www.oracle.com/java/technologies/downloads/java-se-subscription-pricelist.html)
  - **Azul Zulu**: 서버 1대당 월 $25 | [Azul 공식 가격표](https://www.azul.com/products/pricing/)
  - **Red Hat OpenJDK**: RHEL 구독에 포함(별도 JDK 비용 없음) | [Red Hat 공식 사이트](https://access.redhat.com/products/openjdk)
- **비상업적 지원 JDK**
  - **Amazon Corretto, Eclipse Temurin**:  
    - 무료  
    - [Amazon Corretto 공식 사이트](https://aws.amazon.com/corretto/)  
    - [Eclipse Temurin 공식 사이트](https://adoptium.net/)

## 어떤 프로젝트에서 사용?
  - 상업적 지원: 기업, 공공기관, 미션 크리티컬 서비스, 법적 책임이 중요한 환경
  - 비상업적 지원: 개인, 스타트업, 비영리, 실험적/연구 프로젝트

## 주의사항
- SLA, 지원 범위, 지원 기간 등 계약 조건을 꼼꼼히 확인 필요
- 무료 JDK 사용 시, 보안 패치 및 장애 대응을 스스로 책임져야 함
- 상업적 지원이 필요한지, 프로젝트 특성에 따라 신중히 판단해야 함

---
