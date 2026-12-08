# Azure LoanBroker Showcase

The Azure LoanBroker showcase is a comprehensive loan broker implementation following the [structure presented](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ComposedMessagingExample.html) by [Gregor Hohpe](https://www.enterpriseintegrationpatterns.com/gregor.html) in his [Enterprise Integration Pattern](https://www.enterpriseintegrationpatterns.com/) book.

> [!Note]
> The showcase runs locally using Docker; however, due to connection limitations with the Azure Service Bus Emulator, an Azure account is needed for the default setup. The [how to run the example](#how-to-run-the-example) section details how to configure the solution to connect to Azure services. A separate Docker Compose file is available for running the solution using the Azure Service Bus Emulator, but this is a cut down version of the showcase that does not demonstrate the full functionality of NServiceBus.

This is the logical architecture:

![Logical architecture](https://github.com/user-attachments/assets/5f2ef8b0-c7d4-4cef-ab7b-a8561cbd3282)

And this is how that is represented using Azure services:

![Azure Architectural Diagram](img/architecture-view.png)

## What's in the box

The example is composed of:

- A client application, sending loan requests.
- A credit bureau providing the customers' credit score.
- A loan broker service that receives loan requests, enriches them with credit scores and orchestrates communication with downstream banks.
- Three bank adapters, acting like Anti-Corruption layers (ACL), simulate communication with downstream banks offering loans.
- An email sender simulating email communication with customers.

The example also ships the following monitoring services:

- The Particular platform to monitor endpoints, capture and visualize audit messages, and manage failed messages.
- A Prometheus instance to collect, store, and query raw metrics data.
- A Grafana instance with three different metrics dashboards using Prometheus as the data source.
- A Jaeger instance to visualize OpenTelemetry traces.
- OpenTelemetry collector to collect and export metrics and traces to various destinations.

## Requirements

- .NET 10 SDK
- Docker
- Docker Compose (not needed when [running with Aspire](#running-with-aspire))

## How to run the example

The simplest way to run the example is using Docker for both the endpoints and the infrastructure.
The client application, the loan broker service, the e-mail sender, and the bank adapters can be deployed as Docker containers alongside the Particular platform to monitor the system, Azure Service Bus for messaging, SQL Server for persistence, and the additional containers needed for enabling OpenTelemetry observability.

Before running the complete example in Docker, create a local `.env` file from `.env.example` in the root folder and set `AZURE_SERVICE_BUS_CONNECTION_STRING` with your Azure Service Bus connection string.

> [!NOTE]
> The `.env` file is local only and should not be committed.

The initial run will pull several containers required to run the demo. See [Ports](#ports) for the host ports these containers expose — make sure they are free before starting.

To run the complete example in Docker, publish the endpoint container images and start the Compose environment from the root folder:

```shell
dotnet publish src/AzureLoanBrokerShowcase.slnx -c Release --os linux /t:PublishContainer -m:1
docker compose up -d
```

> [!TIP]
> Once the project is running, check out the [Things to try](#things-to-try) section.

The `dotnet publish` command builds projects and publishes Linux container images to the local Docker registry using the .NET SDK built-in container support. The Docker Compose command starts those endpoint images and configures all the additional infrastructural containers.

To stop the running solution and remove all deployed containers, execute the following command from a command prompt:

```shell
docker compose down
```

To run the solution without rebuilding container images, execute the following command:

```shell
docker compose up -d
```

#### Troubleshooting on Windows

- If `dotnet publish` fails, delete the `%TEMP%\Containers\ContentStore` folder and run the command again.
  ```shell
  dotnet publish src/AzureLoanBrokerShowcase.slnx -c Release --os linux /t:PublishContainer -m:1
  docker compose up -d
  ```

- If `docker compose up` fails with `ports are not available` and `An attempt was made to access a socket in a way forbidden by its access permissions` error, it could be that Windows has reserved the port, even though no application is using it. List the reserved ranges with:

  ```shell
  netsh interface ipv4 show excludedportrange protocol=tcp
  ```

  To use a different host port, create a `docker-compose.override.yml` file in the root folder. Docker Compose applies it automatically. For example, to expose Prometheus on port 19090 instead of 9090:

  ```yaml
  services:
    prometheus:
      ports: !override
        - '19090:9090'
  ```

  Do not commit the override file.

### Running with Aspire

The solution includes an [Aspire](https://aspire.dev/) AppHost (`src/AppHost`) that starts the whole showcase with a single command or F5 in the IDE. It uses the [Particular Service Platform Aspire integration](https://docs.particular.net/platform/aspire) for ServiceControl and ServicePulse, and runs the endpoints as local .NET processes, so breakpoints work without any extra setup.

Before starting, make sure:

- Docker is running.
- You have an Azure Service Bus namespace on the Standard tier or higher (NServiceBus uses topics, which the Basic tier doesn't support).
- The host ports listed in [Ports](#ports) are free. A locally installed ServicePulse, for example, uses port 9090 by default.

To run the showcase:

1. Provide the Azure Service Bus connection string to the AppHost.

    The endpoints and the Particular Platform need a connection string with permission to manage queues and topics, because they create them on startup. The connection string of the namespace's `RootManageSharedAccessKey` policy works. To get it:

    - In the [Azure portal](https://portal.azure.com), open the Service Bus namespace, select **Settings** > **Shared access policies** > **RootManageSharedAccessKey**, and copy the **Primary Connection String**.
    - Or, using the Azure CLI:

        ```shell
        az servicebus namespace authorization-rule keys list --resource-group <resource group> --namespace-name <namespace> --name RootManageSharedAccessKey --query primaryConnectionString --output tsv
        ```

    The connection string looks like `Endpoint=sb://<namespace>.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=<key>`.

    Store it as a [user secret](https://learn.microsoft.com/aspnet/core/security/app-secrets) for the AppHost by running the following command from the root folder:

    ```shell
    dotnet user-secrets set ConnectionStrings:transport "<your Azure Service Bus connection string>" --project src/AppHost
    ```

    User secrets are stored in your user profile, outside the repository, so the connection string can't be committed by accident. This only needs to be done once per machine. The AppHost passes the connection string to the endpoints and to ServiceControl.

    To check the stored value, run `dotnet user-secrets list --project src/AppHost`. To change it, run the `set` command again. To remove it, run `dotnet user-secrets remove ConnectionStrings:transport --project src/AppHost`.

    > [!TIP]
    > Instead of a user secret, the connection string can be set in the `ConnectionStrings__transport` environment variable. If it is not set at all, the Aspire dashboard asks for it on startup and can save it to the user secrets for you.

2. Start the AppHost, using one of these options:
    - In Visual Studio or Rider, set `AppHost` as the startup project and press F5.
    - From the root folder, run `dotnet run --project src/AppHost`.
    - If the [Aspire CLI](https://aspire.dev/get-started/install-cli/) is installed, run `aspire run` from the root folder.

3. Open the Aspire dashboard. It opens in the browser automatically, and its login link is also printed in the console. The dashboard shows every resource, its state, its logs, and links to its UI.

    The first run takes a few minutes, because the container images are downloaded and the Credit Bureau image is built. The endpoints start once SQL Server, the Credit Bureau, and the Particular Platform are ready. The client then starts sending loan requests automatically.

4. Explore the running system. Grafana, Prometheus, Jaeger, and ServicePulse use the same host ports as the Docker Compose setup, so the [Things to try](#things-to-try) links work unchanged. The endpoints also send traces and metrics to the Aspire dashboard.

To stop the showcase, stop debugging in the IDE or press `Ctrl+C` in the console. Aspire removes the containers it started. The SQL Server, Prometheus, and Grafana data is kept in Docker volumes for the next run.

The Particular Platform license is read from `license.xml` in the usual [license locations](https://docs.particular.net/nservicebus/licensing/#license-management) or from the `PARTICULARSOFTWARE_LICENSE` environment variable. Without a license, the platform runs in trial mode.

### Running with Azure Service Bus Emulator

To run the cut down version of the showcase with the Azure Service Bus Emulator, execute the following command from the root folder:

```shell
dotnet publish src/AzureLoanBrokerShowcase.slnx -c Release --os linux /t:PublishContainer -m:1
docker compose -f docker-compose-ASB-emulator.yml up -d
```

To stop the emulator-based solution and remove all deployed containers, execute the following command:

```shell
docker compose -f docker-compose-ASB-emulator.yml down
```

> [!NOTE]
> The emulator-based setup is a cut down version of the showcase and excludes Bank2 due to the Azure Service Bus Emulator connection limits. Microsoft has confirmed there are currently no plans to increase these limits: <https://github.com/Azure/azure-service-bus-emulator-installer/issues/58#issuecomment-2984760245>

### Running endpoints from the IDE

> [!TIP]
> The simplest way to debug the endpoints is [running with Aspire](#running-with-aspire), which starts the infrastructure and configures the endpoints automatically. The steps below are for running the endpoints from the IDE without Aspire.

If you prefer to start the endpoints from your IDE to debug the code, make sure the `.env` file is set up as described in [How to run the example](#how-to-run-the-example), then execute the following command from a command prompt in the root directory to start the required infrastructure:

```shell
docker compose --profile infrastructure up -d
```

This starts SQL Server, the Credit Bureau, the Particular Platform, and the observability containers, but not the endpoints. Wait for the containers to become healthy before starting the endpoints.

When the endpoints run outside Docker, they need the following environment variables. Inside Docker, Compose provides them from the `.env` file and the files in the `env` folder.

| Variable | Needed by | Value |
| -------- | --------- | ----- |
| `AZURE_SERVICE_BUS_CONNECTION_STRING` | All endpoints | Your Azure Service Bus connection string (the same value as in `.env`), set as a user environment variable |
| `SQL_CONNECTION_STRING` | All endpoints | `Server=localhost,1433;Database=NServiceBus;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;` |
| `CREDIT_BUREAU_URL` | LoanBroker | `http://localhost:7071/api/score` |

The SQL Server and Credit Bureau values point at `localhost`, because the container host names (`sqlserver`, `creditbureau`) only resolve inside the Docker network. The endpoints send telemetry to the OpenTelemetry Collector on `http://localhost:5318` by default, so no variable is needed for that.

Set the Azure Service Bus connection string as a user environment variable, then restart the IDE so it picks up the change. Do not put it in `launchSettings.json`, because that file is committed to source control.

```powershell
[Environment]::SetEnvironmentVariable("AZURE_SERVICE_BUS_CONNECTION_STRING", "<your Azure Service Bus connection string>", "User")
```

Set the other variables in the environment the IDE starts the endpoints from, for example in the run configuration of each endpoint, or in the `environmentVariables` section of each endpoint's `Properties/launchSettings.json`:

```json
"environmentVariables": {
  "DOTNET_ENVIRONMENT": "Development",
  "SQL_CONNECTION_STRING": "Server=localhost,1433;Database=NServiceBus;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;",
  "CREDIT_BUREAU_URL": "http://localhost:7071/api/score"
}
```

Then start the endpoints from the IDE (for example, using a multiple startup projects configuration). The client is interactive when started from a console: press `F` to send a single loan request, or `L` to send one every second (`S` stops the repeat sends). Pass `--demo` to make it send loan requests automatically.

> [!IMPORTANT]
> Do not run the endpoint containers (`docker compose up -d`) at the same time as the endpoints in the IDE. Both would compete for messages from the same queues. Run `docker compose down` first if the full Docker setup is running.

To stop the infrastructure, execute:

```shell
docker compose --profile infrastructure down
```

### Ports

The endpoint containers (Client, LoanBroker, Bank1/2/3, EmailSender) do not expose host ports — they communicate over Azure Service Bus. The infrastructure containers expose the following ports on the host. Make sure these are free before starting the demo.

#### Default setup (`docker-compose.yml`)

| Port  | Service                                       |
|-------|-----------------------------------------------|
| 1433  | SQL Server (NServiceBus persistence)          |
| 3000  | Grafana                                       |
| 4317  | OpenTelemetry Collector — OTLP gRPC           |
| 5318  | OpenTelemetry Collector — OTLP HTTP           |
| 1234  | OpenTelemetry Collector — Prometheus endpoint |
| 7071  | Credit Bureau (Azure Functions worker)        |
| 8080  | ServiceControl RavenDB Studio                 |
| 9090  | Prometheus                                    |
| 9999  | ServicePulse UI                               |
| 16686 | Jaeger UI                                     |
| 33333 | ServiceControl API                            |
| 33633 | ServiceControl Monitoring API                 |
| 44444 | ServiceControl Audit API                      |

#### Aspire setup (`src/AppHost`)

The Aspire AppHost uses the same host ports for Grafana (3000), Prometheus (9090), ServicePulse (9999), Jaeger (16686), the Credit Bureau (7071), and the OpenTelemetry Collector (5318, 1234). SQL Server, RavenDB, and the ServiceControl instances get random ports, which are listed in the Aspire dashboard.

#### Azure Service Bus Emulator setup (`docker-compose-ASB-emulator.yml`)

The emulator-based setup omits the Particular platform containers (ServiceControl, ServiceControl Audit, ServiceControl Monitoring, ServicePulse) and adds the emulator itself.

| Port  | Service                                       |
|-------|-----------------------------------------------|
| 1433  | SQL Server                                    |
| 3000  | Grafana                                       |
| 4317  | OpenTelemetry Collector — OTLP gRPC           |
| 5318  | OpenTelemetry Collector — OTLP HTTP           |
| 1234  | OpenTelemetry Collector — Prometheus endpoint |
| 5300  | Azure Service Bus Emulator (management)       |
| 5672  | Azure Service Bus Emulator (AMQP)             |
| 7071  | Credit Bureau                                 |
| 9090  | Prometheus                                    |
| 16686 | Jaeger UI                                     |

## Things to try

Once the project is running, here are some things to try. (Links are to `localhost` and will only work when the project is running.)

1. Explore some [traces in the Jaeger UI](http://localhost:16686/search?service=LoanBroker).
    - The green circles are traces where the entire flow completed successfully.
    - The red circles are traces that contain an exception at some point. (Bank3 fails 1/3 of the time.) Click into the failed steps and find the exception message and stack trace in the logs.
2. Check out a selection of [business metrics in Grafana](http://localhost:3000/d/edmhjobnxatc0c/loan-broker-demo?orgId=1&refresh=5s&from=now-15m&to=now&timezone=browser). (User `admin` and password `admin`.)
    - Some metrics are available for individual message types, even though the messages are processed from the same message queue.
    - Many more metrics are available by navigating to [Dashboards](http://localhost:3000/dashboards) and selecting a different dashboard.
3. Explore the [ServicePulse endpoint monitoring dashboard](http://localhost:9999/#/monitoring?historyPeriod=1), then navigate to [LoanBroker](http://localhost:9999/#/monitoring/endpoint/LoanBroker?historyPeriod=1) to see how these metrics are available for individual message types as well.
4. Investigate the EmailSender failures (the code is rigged to fail 5% of the time) in the [ServicePulse Failed Messages view](http://localhost:9999/#/failed-messages/failed-message-groups).
    - Navigate into the failed message group, then to an individual message.
    - Click on the tabs to see how the stack trace, message headers, and message body help a developer to troubleshoot and fix [systemic errors](https://particular.net/blog/but-all-my-errors-are-severe).
    - Return to the [failed message groups view](http://localhost:9999/#/failed-messages/failed-message-groups) and request a retry for the entire batch of failed messages.
    - The message handler will still fail 5% of the time. Click into the message group and see if there are any messages showing Retry Failures.

## Monitoring

The example comes with the [Particular platform](https://docs.particular.net/platform/), automatically available as Docker containers.

Monitoring information is available in [ServicePulse](http://localhost:9999).

## Telemetry

NServiceBus supports OpenTelemetry. Starting with NServiceBus 9.1, the following metrics are available:

- `nservicebus.messaging.successes` - Total number of messages processed successfully by the endpoint
- `nservicebus.messaging.fetches` - Total number of messages fetched from the queue by the endpoint
- `nservicebus.messaging.failures` - Total number of messages processed unsuccessfully by the endpoint
- `nservicebus.messaging.handler_time` - The time the user handling code takes to handle a message
- `nservicebus.messaging.processing_time` - The time the endpoint takes to process a message
- `nservicebus.messaging.critical_time` - The time between when a message is sent and when it is fully processed
- `nservicebus.recoverability.immediate` - Total number of immediate retries requested
- `nservicebus.recoverability.delayed` - Total number of delayed retries requested
- `nservicebus.recoverability.error` - Total number of messages sent to the error queue

For more information, refer to the [NServiceBus OpenTelemetry documentation](https://docs.particular.net/nservicebus/operations/opentelemetry).

All endpoints are configured to send OpenTelemetry traces to Jaeger. To visualize traces, open the [Jaeger dashboard](http://localhost:16686).

Similarly, endpoints send metrics to Prometheus. To visualize metrics, open the [Grafana dashboards](http://localhost:3000/dashboards). The default Grafana credentials are:

- Username: `admin`
- Password: `admin`

> [!NOTE]
> Setting a new password can be skipped. When containers are redeployed, the credentials are reset to their default values.

The example deploys three pre-configured Grafana dashboards:

- The [LoanBroker](http://localhost:3000/d/edmhjobnxatc0b/loanbroker?orgId=1&refresh=5s) dashboard shows various metrics about the business endpoints behavior, such as the differences between the services critical, processing, and handling time.
- The [Loan Broker Demo](http://localhost:3000/d/edmhjobnxatc0c/loan-broker-demo?orgId=1&refresh=5s) dashboard highlights a curated set of business metrics broken down by individual message type, useful for walking through the showcase.
- The [NServiceBus](http://localhost:3000/d/MHqYOIqnz/nservicebus?orgId=1&refresh=5s) dashboard shows the metrics related to message fetches, processing, and failures, grouped by endpoints or message type.

> [!NOTE]
> After running the solution multiple times, it might happen that Grafana suddenly shows random data instead of the expected metrics. To reset the dashboards, stop the solution and delete the Grafana and Prometheus data volumes, then start the solution again:
>
> - Docker Compose: run `docker compose down`, then `docker volume rm <project>_grafana-data <project>_prometheus-data`. `<project>` is the Compose project name, which defaults to the name of the root folder in lowercase (for example `azureloanbrokershowcase`). Run `docker volume ls` to see the exact names.
> - Aspire: stop the AppHost, then run `docker volume rm loanbroker-grafana-data loanbroker-prometheus-data`.
