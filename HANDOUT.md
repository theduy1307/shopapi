# Lab 3.3 — GitHub Actions CI/CD

## Bài toán

Sinh 1 pipeline CI 4 job (build, test, security, package) + 1 workflow deploy bằng OIDC.

## Setup

```powershell
cd C:\Documents\Training\GithubCopilot\Slides\Assets\labs\lab-3.3
code .

# Tạo repo nếu chưa
git init
git remote add origin https://github.com/<you>/shopapi.git
mkdir .github\workflows
```

## Bước 1 — Sinh ci.yml

Edit Mode:

```text
[GOAL] Tạo .github/workflows/ci.yml cho project .NET 8

[TRIGGERS]
- pull_request to main, develop
- push to main
- workflow_dispatch

[JOBS]
1. build: runs-on ubuntu-latest, cache NuGet, setup .NET 8, restore + build Release
2. test: depends build, dotnet test + coverage, fail nếu < 70%
3. security: depends build, dotnet list package --vulnerable, fail nếu có critical
4. package (chỉ push main): depends [test, security], dotnet publish, upload artifact

[CONSTRAINTS]
- actions/* pinned version cụ thể (không @latest)
- Concurrency cancel run cũ khi push mới
- Cache key dựa trên hash packages.lock.json
```

## Bước 2 — Sinh deploy.yml

```text
Tạo .github/workflows/deploy.yml:
- Trigger: workflow_run của ci.yml hoàn thành thành công trên main
- Deploy to Azure App Service slot 'staging'
- Dùng azure/login@v2 với OIDC (federated credentials), KHÔNG publish profile secret
- azure/webapps-deploy@v3
- Sau deploy: smoke test gọi /health endpoint
- Notify Teams/Slack qua webhook (env var SLACK_WEBHOOK)
```

## Bước 3 — Test local (optional)

```powershell
choco install act-cli
act pull_request
```

## Bước 4 — Verify

- [ ] `actions/checkout@v4` pinned
- [ ] Setup-dotnet có cache
- [ ] Coverage threshold 70%
- [ ] Concurrency cancel stale run
- [ ] KHÔNG secret hard-code
- [ ] OIDC cho Azure deploy

## Done khi

- 2 file YAML compile pass (`yamllint`)
- Push lên repo → CI chạy thành công trên 1 PR test
