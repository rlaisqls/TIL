OpenTofu는 MPL 2.0 라이선스였던 마지막 Terraform 코드를 포크해서 만든 오픈소스 IaC 도구이다. HCL 문법, provider, state 형식이 Terraform과 호환되고, 명령만 `terraform` 대신 `tofu`를 쓴다. 그래서 plan·apply·state 같은 기본 개념은 [Terraform](./Terraform.md) 노트의 내용이 그대로 적용된다. Linux Foundation 프로젝트로 시작했고 2025-04-23에 CNCF Sandbox 프로젝트가 됐다([CNCF](https://www.cncf.io/projects/opentofu/)). 아래 설명은 v1.13.11 기준이다.

HashiCorp는 2023-08-10에 이후 릴리스하는 모든 제품의 라이선스를 MPL 2.0에서 BSL(Business Source License) 1.1로 바꾼다고 발표했다([HashiCorp adopts Business Source License](https://www.hashicorp.com/blog/hashicorp-adopts-business-source-license)). 발표가 겨냥한 대상은 HashiCorp와 경쟁하는 상용 서비스였다. 최종 사용자의 사내 사용은 그대로 허용되지만, Terraform을 실행해 주는 서비스를 파는 회사는 새 버전을 쓸 수 없게 된다.

Terraform 저장소에서 경계는 1.5와 1.6 사이에 있다. `v1.5.7` 태그의 `LICENSE`는 MPL 2.0이고([v1.5.7 LICENSE](https://github.com/hashicorp/terraform/blob/v1.5.7/LICENSE)), `v1.6.0` 태그의 `LICENSE`는 BSL 1.1이다([v1.6.0 LICENSE](https://github.com/hashicorp/terraform/blob/v1.6.0/LICENSE)). v1.6.0 LICENSE의 Additional Use Grant는 production 사용을 허용하되, HashiCorp 제품과 경쟁하는 방식으로 제3자에게 호스팅하거나 내장해 제공하는 것은 빼 둔다. 각 버전은 공개 4년 뒤(Change Date)에 MPL 2.0으로 바뀐다.

포크까지의 일정은 다음과 같다([OpenTofu release candidate is out](https://opentofu.org/blog/opentofu-release-candidate-is-out/)).

1. 2023-08-15 OpenTF manifesto를 공개하고 HashiCorp에 라이선스 변경 철회를 요청했다.
2. 2023-08-25 철회가 없자 포크를 발표했다([OpenTofu Announces Fork of Terraform](https://opentofu.org/blog/opentofu-announces-fork-of-terraform/)).
3. 2023-09-20 Linux Foundation에 들어가면서 이름을 OpenTofu로 바꿨다.
4. 2024-01-10 첫 안정 버전 v1.6.0을 냈다.

포크 발표문은 갑자기 바뀌지 않을 널리 쓰이는 오픈소스 라이선스를 유지하는 것, 기능을 특정 회사의 이익이 아니라 커뮤니티에 주는 가치로 받아들이는 것, 공개 RFC로 변경을 제안받는 것을 원칙으로 내세웠다. 같은 글은 재단에 들어가는 이유로, 재단이 프로젝트를 맡아야 라이선스가 계속 오픈소스로 남고 특정 벤더에 치우치지 않는다는 점을 든다. 지금도 저장소의 `LICENSE`는 MPL 2.0이다.

기술 방향은 Technical Steering Committee(TSC)가 정한다([GOVERNANCE.md](https://github.com/opentofu/org/blob/aa9b59adea82c4369f4ae70a8ffde30403e8a93c/GOVERNANCE.md)). 특정 회사의 영향력을 제한하는 조항은 charter에 있다. TSC가 5명 이상일 때 같은 회사(또는 관계사) 소속 위원이 몇 명이든 그들의 표는 합쳐서 2표로 제한된다([CHARTER.md](https://github.com/opentofu/org/blob/aa9b59adea82c4369f4ae70a8ffde30403e8a93c/CHARTER.md#L66)).

## Terraform과 비교

OpenTofu의 첫 버전 번호는 1.6.0이었고, 이후 두 도구는 따로 기능을 추가했다. 아래는 OpenTofu 릴리스 공지에 나온 기능 중 Terraform과의 차이가 큰 것이다. Terraform 열은 Terraform v1.17.3 소스에서 직접 확인한 것만 적었다.

| 버전 | OpenTofu 기능 | Terraform v1.17.3 |
|---|---|---|
| 1.7 | state·plan 파일 암호화([1.7.0](https://opentofu.org/blog/opentofu-1-7-0/)) | `key_provider` 같은 설정이 소스에 없다. |
| 1.7 | provider가 설정에 따라 함수를 동적으로 정의하는 기능 | 확인하지 않았다. |
| 1.8 | 변수·local을 module `source`, backend 설정, 암호화 설정에 쓰는 early evaluation, `.tofu` 확장자([1.8.0](https://opentofu.org/blog/opentofu-1-8-0/)) | 확인하지 않았다. |
| 1.9 | provider 블록의 `for_each`([1.9.0](https://opentofu.org/blog/opentofu-1-9-0/)) | `for_each`는 "향후 버전을 위한 예약어"로 막혀 있다([provider.go](https://github.com/hashicorp/terraform/blob/ae1d170d0a48b0b5f70666c43d6d190c9ca49b55/internal/configs/provider.go#L118-L128)). |
| 1.9 | `-exclude` 플래그로 특정 리소스를 빼고 plan | 인자 파서에 `-target`은 있지만 `-exclude`는 없다([extended.go](https://github.com/hashicorp/terraform/blob/ae1d170d0a48b0b5f70666c43d6d190c9ca49b55/internal/command/arguments/extended.go#L284)). |
| 1.10 | OCI 레지스트리로 provider·module 배포([1.10.0](https://opentofu.org/blog/opentofu-1-10-0/)) | 확인하지 않았다. |
| 1.11 | `lifecycle { enabled = ... }` 메타 인자([1.11.0](https://opentofu.org/blog/opentofu-1-11-0/)) | 확인하지 않았다. |

`.tofu` 확장자는 갈라진 문법 때문에 생겼다. 같은 디렉터리에 `main.tf`와 `main.tofu`가 있으면 OpenTofu는 `main.tf`를 무시하고 `main.tofu`를 읽는다. 1.8 공지는 "Terraform이 이 새 언어 기능을 지원하지 않으므로" 이 확장자를 도입했다고 설명한다. module 작성자는 OpenTofu 전용 기능을 `.tofu`에 쓰고, `.tf`에는 Terraform에서도 도는 코드를 남겨 두 도구를 함께 지원할 수 있다.

v1.6.0은 Terraform을 그대로 대체하는(drop-in replacement) 도구로 소개됐다([OpenTofu is going GA](https://opentofu.org/blog/opentofu-is-going-ga/)). 지금은 OpenTofu 전용 기능을 `.tf` 파일에 쓰는 순간 그 코드는 Terraform에서 돌지 않으므로, 두 도구 사이를 오가려면 어느 쪽 전용 기능을 썼는지부터 확인해야 한다.

## State 암호화

Terraform의 state 파일에는 DB 비밀번호, access key 같은 값이 평문으로 들어간다. S3 backend의 서버 측 암호화를 켜도 버킷 읽기 권한이 있는 사람이나 서비스는 복호화된 평문을 그대로 받는다. OpenTofu 1.7은 `tofu`가 state와 plan을 backend에 쓰기 전에 직접 암호화한다([State and Plan Encryption](https://opentofu.org/docs/language/state/encryption/)). 그래서 backend는 암호문만 보관한다. Terraform v1.17.3 소스에는 이에 해당하는 설정이 없다.

설정은 키를 어디서 가져올지 정하는 `key_provider`와, 그 키로 어떻게 암호화할지 정하는 `method`로 나뉜다. 아래는 이미 평문 state가 있는 프로젝트에 passphrase 기반 암호화를 켜는 예시이다.

```hcl
variable "passphrase" {
  sensitive = true
}

terraform {
  encryption {
    key_provider "pbkdf2" "main" {
      passphrase = var.passphrase # 16자 이상
    }

    method "aes_gcm" "main" {
      keys = key_provider.pbkdf2.main
    }

    method "unencrypted" "migrate" {}

    state {
      method = method.aes_gcm.main

      # 기존 평문 state를 읽기 위한 fallback. 한 번 apply한 뒤 지운다.
      fallback {
        method = method.unencrypted.migrate
      }
    }
  }
}
```

암호화 설정에 `var.passphrase`를 쓸 수 있는 것은 1.8의 early evaluation 덕분이다. key provider로는 passphrase 외에 AWS KMS, GCP KMS, Azure Key Vault, OpenBao를 쓸 수 있다.

`fallback`이 필요한 이유는 암호화를 켜면 OpenTofu가 평문 state를 읽기를 거부하기 때문이다. 누군가 backend에 조작된 평문 state를 넣어도 받아들이지 않게 하려는 장치이다. 문서는 이 기능이 막지 못하는 것도 적어 둔다.

- **데이터 손실** 키를 잃어버리면 state를 복구할 수 없다. 켜기 전에 평문 state를 백업하라고 권한다.
- **replay 공격** 공격자가 예전의 정상 암호문 state나 plan을 넣는 것은 막지 못한다.
- **실행자** `tofu`를 실행하는 사람은 복호화된 값을 볼 수 있다. 그래서 문서는 production의 `plan`과 `apply`를 CI에서만 실행해 키와 값을 사람에게서 떼어 두라고 권한다.

---
참고

- <https://www.hashicorp.com/blog/hashicorp-adopts-business-source-license>
- <https://github.com/hashicorp/terraform/blob/v1.5.7/LICENSE>
- <https://github.com/hashicorp/terraform/blob/v1.6.0/LICENSE>
- <https://opentofu.org/blog/opentofu-announces-fork-of-terraform/>
- <https://opentofu.org/blog/opentofu-release-candidate-is-out/>
- <https://opentofu.org/blog/opentofu-is-going-ga/>
- <https://opentofu.org/blog/opentofu-1-7-0/>
- <https://opentofu.org/blog/opentofu-1-8-0/>
- <https://opentofu.org/blog/opentofu-1-9-0/>
- <https://opentofu.org/blog/opentofu-1-10-0/>
- <https://opentofu.org/blog/opentofu-1-11-0/>
- <https://opentofu.org/docs/language/state/encryption/>
- <https://github.com/opentofu/org/blob/aa9b59adea82c4369f4ae70a8ffde30403e8a93c/GOVERNANCE.md>
- <https://github.com/opentofu/org/blob/aa9b59adea82c4369f4ae70a8ffde30403e8a93c/CHARTER.md>
- <https://github.com/hashicorp/terraform/blob/ae1d170d0a48b0b5f70666c43d6d190c9ca49b55/internal/configs/provider.go>
- <https://github.com/hashicorp/terraform/blob/ae1d170d0a48b0b5f70666c43d6d190c9ca49b55/internal/command/arguments/extended.go>
- <https://www.cncf.io/projects/opentofu/>
