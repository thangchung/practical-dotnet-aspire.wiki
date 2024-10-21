# Features 

## SW Architecture

- https://microservices.io/post/architecture/2024/04/14/architecture-is-multi-dimensional.html
- arc42 and C4 Model: https://newsletter.techworld-with-milan.com/p/documenting-software-architectures
- EA in 1-pager: https://eaonapage.com/Enterprise%20Architecture%20on%20a%20Page%20(v2.1).pdf

## Poly repos with .NET Aspire

- https://github.com/dotnet/aspire/discussions/1137#discussioncomment-8960478
  - Article: https://dev.to/dutchskull/poly-repo-support-for-dotnet-aspire-14d5
  - https://github.com/Dutchskull/Aspire.PolyRepo

### git-repo - mono repo vs poly-repos

- https://git-repo.info/en/2020/03/agit-flow-and-git-repo/

## Modular monolith
- https://github.com/SSWConsulting/SSW.VerticalSliceArchitecture/blob/main/src/VerticalSliceArchitectureTemplate/Host/ExceptionHandler.cs

## DevEx
- Lovely `devcontainer` set up: https://github.com/aliencube/aspire-contribs/blob/main/.devcontainer/on-create.sh

## Restarting services from the dashboard

- https://github.com/dotnet/aspire/issues/295

## Transactional Outbox

- https://dev.to/bibendi/transactional-outbox-from-idea-to-open-source-34ia
- https://github.com/adimiko/TransactionalBox
- https://github.com/event-driven-io/Blumchen
- https://github.com/rebus-org/Freakout

## Ef Interceptor
- Audit: https://www.milanjovanovic.tech/blog/how-to-use-ef-core-interceptors
  - Sample: https://github.com/MehdiMst00/AuditLogManager

## Feature Toggles
- https://martinfowler.com/bliki/FeatureFlag.html
- https://martinfowler.com/articles/feature-toggles.html
- https://openfeature.dev/docs/reference/technologies/server/dotnet
  - Make it work with .NET FeatureManagement: https://github.com/open-feature/dotnet-sdk-contrib/tree/main/test/OpenFeature.Contrib.Providers.FeatureManagement.Test

## Multiple message types on one topic (Kafka) - MassTransit
- https://github.com/MassTransit/MassTransit/discussions/2556

## OpenTelemetry stuff
- Logging and tracing visualizer (try it) => https://github.com/asynkron/TraceLens
- Custom Otel: https://blog.codingmilitia.com/2023/09/05/observing-dotnet-microservices-with-opentelemetry-logs-traces-metrics/

## Heterogeneous (multiple languages)
- https://learn.microsoft.com/en-us/dotnet/aspire/community-toolkit/overview
- Nodejs: https://github.com/dotnet/aspire-samples/blob/main/samples/AspireWithNode/AspireWithNode.AppHost/Program.cs
- Python: https://github.com/dotnet/aspire/tree/main/playground/python
  - Flask: https://github.com/wmeints/aspire-python/tree/main/sample/apps/flask-service
  - Flask Otel: https://tonybaloney.github.io/posts/using-dotnet-aspire-dashboard-for-python-opentelemetry.html
- Java: https://github.com/dotnet/aspire/issues/4491
  - https://github.com/aliencube/aspire-contribs
- And the sample should be like https://github.dev/jeastham1993/PlantBasedPizza

## AI

- https://github.com/parthshethia786/chatapp-dotnetAspire-ollama-phi3
- Code review on Github actions with OpenAI: https://github.com/bacongobbler/azure-blob-storage-upload/blob/main/.github/workflows/code-review.yml#L24
  - Sample: https://github.com/bacongobbler/azure-blob-storage-upload/pull/38  