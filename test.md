---
title: AWS Cognito + Spring Security 6
description: "AWS Cognito + Spring Security 6: 완벽한 인증/인가 모듈 구축 가이드"
date: "2026-01-23T09:00:00+09:00"
---

![AWS Cognito + Spring Security 6 아키텍처](https://github.com/user-attachments/assets/521bc688-2db3-4da2-9fe6-287c149488ae)

### 🏗️ 핵심 아키텍처 포인트

### 1. 로그인 분리 및 CustomOidcUserService

> **"람다 트리거 버전 확인"** 액세스 토큰(Access Token)에 커스텀 클레임을 추가하려면 반드시 **Pre Token Generation v2.0**을 선택해야 합니다. v1.0은 ID 토큰만 수정 가능하므로 주의하세요!

> **"Spring Security 인가 설정"** `CustomJwtAuthenticationConverter`를 만들 때, `cognito:groups`는 리스트 형태이므로 이를 `ROLE_ADMIN`, `ROLE_USER` 형태의 `SimpleGrantedAuthority`로 변환해주는 매핑 로직이 필수입니다.

### 🏗️ 핵심 아키텍처 포인트

### 1. 로그인 분리 및 CustomOidcUserService

> **"람다 트리거 버전 확인"** 액세스 토큰(Access Token)에 커스텀 클레임을 추가하려면 반드시 **Pre Token Generation v2.0**을 선택해야 합니다. v1.0은 ID 토큰만 수정 가능하므로 주의하세요!

> **"Spring Security 인가 설정"** `CustomJwtAuthenticationConverter`를 만들 때, `cognito:groups`는 리스트 형태이므로 이를 `ROLE_ADMIN`, `ROLE_USER` 형태의 `SimpleGrantedAuthority`로 변환해주는 매핑 로직이 필수입니다.
