# spring-app2

Spring Boot Maven service scaffolded by Red Hat Developer Hub.

## Package

- **Group ID:** `io.demo`
- **Artifact ID:** `springapp2`
- **Namespace:** `spring-demos2`

## Where to look in Developer Hub

| Tab / area | What it shows |
|------------|----------------|
| **CI** | GitHub Actions runs from this repository |
| **Issues** | GitHub Issues for the repo |
| **CD** | Argo CD Application `spring-app2` |
| **Topology / Kubernetes** | Workload in `spring-demos2` |
| **Image Registry** | Quay demo image (`openshifttest/hello-openshift`) until CI pushes your build |
| **Docs** | These TechDocs pages |
| **ServiceNow** | Incidents linked with entity id `spring-app2` |

## Local build

```bash
mvn -B test package
```

GitHub Actions CI uses the same Maven flow (wrapper jar in the skeleton is incomplete, so CI uses `setup-java`’s Maven).
