# 🏗️ Illkam AWS Infrastructure Guide

> **Last Updated:** January 2026
> **Purpose:** 프로덕션에서 사용 중인 모든 AWS 리소스에 대한 문서

---

## 📋 Quick Reference Table

| Resource      | Name/ID             | Status        | Purpose           |
| ------------- | ------------------- | ------------- | ----------------- |
| 🖥️ EC2       | i-0504f36158487be82 | ✅ **ACTIVE**  | 메인 API 서버         |
| 🖥️ EC2       | i-030627785fb6c9e9b | ✅ **ACTIVE**  | 채팅 서버             |
| 🖥️ EC2       | i-09a97f84945281a48 | ⚠️ **UNUSED** | 데이터베이스 서버 #1      |
| 🖥️ EC2       | i-0d6a6610087c660a8 | ⚠️ **UNUSED** | 데이터베이스 서버 #2      |
| 🖥️ EC2       | i-0c854b03ff477ecca | ⚠️ **UNUSED** | 대기 백엔드            |
| 🗄️ RDS       | ilkkam-main         | ✅ **ACTIVE**  | 프로덕션 MySQL 데이터베이스 |
| ⚡ ElastiCache | illkkam-ipfcj8      | ✅ **ACTIVE**  | 프로덕션 Redis 캐시     |
| ⚖️ ALB        | illkkam-lb          | ✅ **ACTIVE**  | 로드 밸런서            |

---

## 🌐 Domain Configuration

| Domain            | Points To              | Purpose      |
| ----------------- | ---------------------- | ------------ |
| `api.ilkkam.com`  | AWS ALB (illkkam-lb)   | 메인 API 엔드포인트 |
| `chat.ilkkam.com` | Separate Load Balancer | 채팅 서비스       |
| `www.ilkkam.com`  | S3 Static Website      | 웹 프론트엔드      |

---

## 🔁 Production Request Flow

```
┌─────────────────┐
│  Users/Apps     │
└────────┬────────┘
         ↓
┌─────────────────┐
│  Route 53 DNS   │
└────────┬────────┘
         ↓
┌─────────────────────────────────────┐
│  AWS ALB (illkkam-lb)               │
│  DNS: illkkam-lb-742573060...       │
│  SSL: *.ilkkam.com (ACM)            │
└────────┬────────────────────────────┘
         ↓
┌─────────────────────────────────────┐
│  EC2: Main App Server               │
│  i-0504f36158487be82                │
│  Port: 8080 (Spring Boot)           │
└────────┬────────────────────────────┘
         ↓
┌─────────────────┐     ┌─────────────────┐
│  AWS RDS MySQL  │     │ AWS ElastiCache │
│  ilkkam-main    │     │ Redis Serverless│
└─────────────────┘     └─────────────────┘
```

---

## 🖥️ EC2 Instances - Detailed Breakdown

### ✅ ACTIVE: Main Application Server

| Property          | Value                   |
| ----------------- | ----------------------- |
| **Instance ID**   | `i-0504f36158487be82`   |
| **Name**          | Main Application Server |
| **Public IP**     | `43.201.64.46`          |
| **Instance Type** | t3.medium               |
| **Role**          | 프로덕션 API 서버             |
| **Status**        | ✅ **ACTIVELY USED**     |

**What's Running:**

* ✅ Java Spring Boot API (Port 8080)
* ✅ RDS MySQL 연결됨
* ✅ ElastiCache Redis 연결됨

**Application Location:**

```
/home/ubuntu/illkam_backend/illkam_backend-main
```

**How to Deploy:**

```bash
nohup java -jar build/libs/illkam-0.0.1-SNAPSHOT.jar --ACTIVE=prod &
```

---

### ✅ ACTIVE: Chat Server

| Property          | Value                         |
| ----------------- | ----------------------------- |
| **Instance ID**   | `i-030627785fb6c9e9b`         |
| **Name**          | chat                          |
| **Public IP**     | `43.203.16.29`                |
| **Instance Type** | c6i.large (Compute Optimized) |
| **Role**          | 채팅 / 실시간 서비스                  |
| **Status**        | ✅ **ACTIVELY USED**           |

**Purpose:**

* 💬 채팅 백엔드 서비스
* 🔄 WebSocket / 실시간 통신
* ⚙️ 연산량이 많은 작업 처리

---

### ⚠️ UNUSED: Database Server #1

| Property          | Value                         |
| ----------------- | ----------------------------- |
| **Instance ID**   | `i-09a97f84945281a48`         |
| **Public IP**     | `52.78.171.225`               |
| **Instance Type** | t3.medium                     |
| **Role**          | 자체 호스팅 데이터베이스                 |
| **Status**        | ⚠️ **NOT USED IN PRODUCTION** |

**Services Installed (but not used by app):**

* MySQL (Port 3306)
* PostgreSQL (Port 5432)
* Redis (Port 6379)

> **Note:** 현재 프로덕션은 AWS RDS와 ElastiCache를 사용함.
> **Recommendation:** 비용 절감을 위해 중지 가능.

---

### ⚠️ UNUSED: Database Server #2

| Property          | Value                         |
| ----------------- | ----------------------------- |
| **Instance ID**   | `i-0d6a6610087c660a8`         |
| **Public IP**     | `13.124.95.54`                |
| **Instance Type** | t3.medium                     |
| **Role**          | 자체 호스팅 데이터베이스                 |
| **Status**        | ⚠️ **NOT USED IN PRODUCTION** |

**Services Installed (but not used by app):**

* MySQL (Port 3306)
* PostgreSQL (Port 5432)
* Redis (Port 6379)

> **Note:** 현재 프로덕션은 AWS RDS와 ElastiCache를 사용함.
> **Recommendation:** 비용 절감을 위해 중지 가능.

---

### ⚠️ UNUSED: Standby Backend

| Property          | Value                        |
| ----------------- | ---------------------------- |
| **Instance ID**   | `i-0c854b03ff477ecca`        |
| **Name**          | illkam-base                  |
| **Public IP**     | `43.201.57.229`              |
| **Instance Type** | t3.small                     |
| **Role**          | 대기 / 장애조치                    |
| **Status**        | ⚠️ **IDLE - NO APP RUNNING** |

**Contains:**

* 백엔드 소스 코드 (실행 중 아님)
* 이전 배포 파일

> **Purpose:** 장애 대응 또는 블루-그린 배포를 위한 백업 서버
> **Recommendation:** 비상 시를 대비해 유지하거나, 비용 절감을 위해 중지 가능.

---

## 🗄️ Database (AWS RDS)

| Property           | Value                                                       |
| ------------------ | ----------------------------------------------------------- |
| **DB Identifier**  | `ilkkam-main`                                               |
| **Engine**         | MySQL Community                                             |
| **Instance Class** | db.t4g.micro                                                |
| **Endpoint**       | `ilkkam-main.cpo0ik08orqa.ap-northeast-2.rds.amazonaws.com` |
| **Port**           | 3306                                                        |
| **Public Access**  | ❌ No (Private only)                                         |
| **Status**         | ✅ **ACTIVELY USED**                                         |

**Connection String:**

```
jdbc:mysql://ilkkam-main.cpo0ik08orqa.ap-northeast-2.rds.amazonaws.com:3306/illkam
```

---

## ⚡ Cache (AWS ElastiCache)

| Property     | Value                                                |
| ------------ | ---------------------------------------------------- |
| **Name**     | illkkam-ipfcj8                                       |
| **Type**     | Redis Serverless                                     |
| **Endpoint** | `illkkam-ipfcj8.serverless.apn2.cache.amazonaws.com` |
| **Port**     | 6379                                                 |
| **SSL**      | ✅ Enabled                                            |
| **Status**   | ✅ **ACTIVELY USED**                                  |

---

## ⚖️ Load Balancer (AWS ALB)

| Property            | Value                                                   |
| ------------------- | ------------------------------------------------------- |
| **Name**            | illkkam-lb                                              |
| **Type**            | Application Load Balancer                               |
| **DNS**             | `illkkam-lb-742573060.ap-northeast-2.elb.amazonaws.com` |
| **SSL Certificate** | `*.ilkkam.com` (ACM)                                    |
| **Target Group**    | illkkam-target-group                                    |

**Listeners:**

| Protocol | Port | Action     |
| -------- | ---- | ---------- |
| HTTP     | 80   | 타겟 그룹으로 전달 |
| HTTPS    | 443  | 타겟 그룹으로 전달 |

---

## 💰 Cost Optimization Recommendations

### 비용 절감을 위해 중지 가능한 인스턴스:

| Instance                      | Monthly Cost (Est.) | Can Stop?                |
| ----------------------------- | ------------------- | ------------------------ |
| i-09a97f84945281a48 (DB #1)   | ~$30-40             | ✅ Yes                    |
| i-0d6a6610087c660a8 (DB #2)   | ~$30-40             | ✅ Yes                    |
| i-0c854b03ff477ecca (Standby) | ~$15-20             | ✅ Yes (failover가 필요 없다면) |

**Potential Savings:** 월 ~$75-100

### 반드시 유지해야 하는 인스턴스:

| Instance            | Reason            |
| ------------------- | ----------------- |
| i-0504f36158487be82 | 메인 API - 프로덕션 트래픽 |
| i-030627785fb6c9e9b | 채팅 서비스            |

---

## ⚠️ Security Issues to Fix

| Issue              | Severity  | Location         | Fix                             |
| ------------------ | --------- | ---------------- | ------------------------------- |
| MySQL 공개 노출        | 🔴 HIGH   | DB Server #1, #2 | security group에서 port 3306 차단   |
| PostgreSQL 공개 노출   | 🔴 HIGH   | DB Server #1, #2 | security group에서 port 5432 차단   |
| Redis 공개 노출        | 🔴 HIGH   | Standby server   | security group에서 port 6379 차단   |
| private subnet 미사용 | 🟡 MEDIUM | 전체 서버            | DB / cache를 private subnet으로 이동 |

---

## 📊 Architecture Summary

```
┌────────────────────────────────────────────────────────────────────┐
│                         PRODUCTION STACK                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐                                                   │
│  │   Route 53  │ ← api.ilkkam.com / chat.ilkkam.com               │
│  └──────┬──────┘                                                   │
│         ↓                                                          │
│  ┌─────────────┐                                                   │
│  │  AWS ALB    │ ← SSL termination (*.ilkkam.com)                 │
│  └──────┬──────┘                                                   │
│         ↓                                                          │
│  ┌──────────────────────────────────────┐                         │
│  │           EC2 Instances              │                         │
│  │  ┌────────────┐    ┌────────────┐   │                         │
│  │  │ Main API   │    │   Chat     │   │                         │
│  │  │ (Spring)   │    │ (c6i)      │   │                         │
│  │  └─────┬──────┘    └────────────┘   │                         │
│  └────────┼─────────────────────────────┘                         │
│           ↓                                                        │
│  ┌────────────────────────────────────┐                           │
│  │         AWS Managed Services        │                          │
│  │  ┌────────────┐  ┌──────────────┐  │                          │
│  │  │  RDS MySQL │  │ ElastiCache  │  │                          │
│  │  │ (ilkkam)   │  │   (Redis)    │  │                          │
│  │  └────────────┘  └──────────────┘  │                          │
│  └────────────────────────────────────┘                           │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│                     UNUSED / STANDBY RESOURCES                      │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐                   │
│  │ DB Server  │  │ DB Server  │  │  Standby   │                   │
│  │    #1      │  │    #2      │  │  Backend   │                   │
│  │ (UNUSED)   │  │ (UNUSED)   │  │  (IDLE)    │                   │
│  └────────────┘  └────────────┘  └────────────┘                   │
│                                                                     │
│  💡 월 ~$75-100 절감을 위해 중지 가능                              │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

---

## 🔑 Quick Access Commands

### SSH to Main Server:

```bash
ssh -i your-key.pem ubuntu@43.201.64.46
```

### SSH to Chat Server:

```bash
ssh -i your-key.pem ubuntu@43.203.16.29
```

### Check Application Status:

```bash
ps aux | grep java
```

### View Application Logs:

```bash
tail -f /home/ubuntu/illkam_backend/illkam_backend-main/nohup.out
```

### Restart Application:

```bash
cd /home/ubuntu/illkam_backend/illkam_backend-main
pkill java
nohup java -jar build/libs/illkam-0.0.1-SNAPSHOT.jar --ACTIVE=prod &
```

---

## 📝 Individual Instance Documentation

각 인스턴스에 대한 상세 정보는 아래 문서를 참고하세요:

* [i-0504f36158487be82.md](i-0504f36158487be82.md) - Main App Server
* [i-030627785fb6c9e9b.md](i-030627785fb6c9e9b.md) - Chat Server
* [i-09a97f84945281a48.md](i-09a97f84945281a48.md) - DB Server #1
* [i-0d6a6610087c660a8.md](i-0d6a6610087c660a8.md) - DB Server #2
* [i-0c854b03ff477ecca.md](i-0c854b03ff477ecca.md) - Standby Backend
* [Load Balancer.md](Load%20Balancer.md) - ALB 상세
* [RDS.md](RDS.md) - Database 상세
