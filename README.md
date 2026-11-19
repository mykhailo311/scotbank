# ScotBank

A server-rendered investment banking web app built in Java. Investors log in, see their cash balance and transactions, track open stock/ETF positions with realised and unrealised P&L, view how their portfolio is categorised, and get an estimated capital gains tax report per year.

Built as a team project at the University of Strathclyde (Agile sprints, GitLab CI/CD), mentored by JP Morgan engineers.

## Screenshots

### Dashboard

![Dashboard](docs/dashboard.png)

The landing page after login. A banner greets the investor and shows their current cash balance. Below it, quick-action cards link to the tax report, investment analytics, cash management and contact page, followed by a list of recent transactions (deposits, buys and sells with ticker, timestamp and amount) with a "Show all" link to the full paginated history.

### Positions

![Positions](docs/positions.png)

Open holdings with realised and unrealised P&L. Summary cards at the top show total value, total invested, unrealised P&L and realised P&L, with gains in green and losses in red. The table lists each ticker with shares held, current value, unrealised P&L (absolute and percentage) and realised P&L. The "Last Updated" timestamp shows when prices were last fetched, and the **Refresh Prices** button pulls the latest ones on demand.

### Portfolio categorisation

![Portfolio categorisation](docs/categorisation.png)

A breakdown of the investor's holdings by category. The header shows invested value, cash balance and total portfolio value. Tabs switch the grouping between **Country**, **Region** and **Industry**. A pie chart shows the split, and the table beside it lists each holding's ticker, name, shares, value, share of its category and share of the total portfolio.

## Features

- **Login and sessions:** investor login with cookie-based sessions.
- **Cash management:** account balance and cash transactions per investor.
- **Transactions:** paginated transaction history.
- **Instruments:** browse equities and ETFs, including ETF constituents.
- **Positions and P&L:** per-ticker position tracking with average buy price, cost basis, current value, and realised/unrealised P&L. Prices can be refreshed on demand.
- **Portfolio categorisation:** breakdown of an investor's holdings by category.
- **Tax report:** realised gains and losses per year, netted, with the annual allowance applied and an estimated tax liability (see [How the tax report works](#how-the-tax-report-works)).

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Web framework | [Jooby 4](https://jooby.io) (Netty), annotation-based MVC controllers |
| Templating | Handlebars (`.hbs` views), plain JS and CSS assets |
| Database | H2 with HikariCP connection pooling, plain JDBC repositories |
| External data | REST API (Unirest + Gson) for investors, transactions, equities, ETFs and price history |
| Testing | JUnit 5, Mockito, Jooby test utilities, JaCoCo coverage, Bruno endpoint collection |
| Build and CI | Maven (wrapper included), GitLab CI/CD with SonarQube quality gate |

## Architecture

```
controller/       HTTP layer: routes, session handling, view models
service/          Business logic: positions, P&L, tax report, API client
repository/       JDBC data access (investors, transactions, prices, instruments)
model/ + dto/     Domain objects and API payloads
resources/views/  Handlebars templates
```

On startup the app creates the schema, pulls investors, transactions, equities, ETFs and price history from the external API (following its pagination tokens), and stores everything in H2. All pages then read from the local database.

Positions are rebuilt from executed transactions: each BUY updates shares and average buy price, each SELL realises P&L against that average. Unrealised P&L uses the latest stored price.

## Getting started

**Requirements:** JDK 21. Maven is not needed, the wrapper is included.

```bash
# run (Linux / macOS)
./mvnw clean jooby:run

# run (Windows)
./mvnw.cmd clean jooby:run

# build an executable jar
./mvnw clean package
java -jar target/scotbank-1.0.0.jar
```

The app starts on Jooby's default port (`http://localhost:8080`). On first start it loads data from the external API, which can take a moment. A local H2 web console is started on port `8082` for inspecting the database.

## Testing

```bash
./mvnw test
```

The suite covers models, DTOs, repositories, services, implementations and controllers at both unit level (Mockito) and integration level (Jooby test client). JaCoCo generates a coverage report during the build. The `conf/Endpoint_Tests` folder holds a [Bruno](https://www.usebruno.com) request collection for manual endpoint checks.

## CI/CD

`.gitlab-ci.yml` runs two jobs on every pipeline:

1. `maven_package`: builds the jar and stores it as an artifact.
2. `sonarqube-scan`: runs `mvn verify` with SonarQube analysis and fails the pipeline if the quality gate fails.

## How the tax report works

For a selected year, the report takes every executed SELL in that year and compares the proceeds to the average-cost basis of the shares sold:

1. Gains and losses are summed separately and netted.
2. An annual allowance of £3,000 is applied to net gains.
3. The remainder is taxed at a flat 24% to give the estimated liability.

This is a simplified model for demonstration purposes, not tax advice.

## Known limitations

- Money values use `double`. A production system would use `BigDecimal`.
- Tax is a simplification: average-cost basis, one flat 24% rate, grouped by calendar year. It does not implement share pooling, same-day or 30-day matching rules, or the UK tax year boundary (6 April).
- Sessions are stored in memory, so they reset on restart.
- Data comes from a course-provided API, so the app needs network access on first start.

## Contributors

Boyd Scott, Mykhailo Shalavin, Patrick Hagen, Jack Burnett, Finlay Glen