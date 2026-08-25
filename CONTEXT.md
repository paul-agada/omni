# OMNI (Meridian Invest field sales)

Field-sales context for a Malaysian unit-trust distributor. OMNI is the system of record for field activity. The registry remains the system of record for holdings and prices.

## Language

### People and identity

**Adviser**:
A licensed salesperson who owns a Book and may place Orders.
_Avoid_: agent, UTC, user, consultant, FA

**Group Leader**:
An Adviser who also sees production, CPD, and Books for a named group of Advisers.
_Avoid_: manager, supervisor, Upline

**Investor**:
A person OMNI serves. Either NTB or ETB, never both.
_Avoid_: client, customer, account, user

**NTB**:
An Investor not yet confirmed on the unit-holder registry.
_Avoid_: prospect, lead, new client

**ETB**:
An Investor who already has a unit-holder record.
_Avoid_: existing client, unitholder (as the name of the person)

**Book**:
The set of Investors an Adviser is allowed to see and service.
_Avoid_: pipeline, CRM, portfolio

**Adviser ID** / **Investor ID**:
Codes the identity directory knows. Unknown IDs must not transact.

### Money and product

**Fund**:
A unit-trust product with a code, risk class, minimum Subscribe amount, and an EPF-eligible flag.
_Avoid_: product, scheme, stock, plan

**Holding**:
Units, cost, and current value of one Investor in one Fund, imported from the registry.
_Avoid_: position, balance

**Cash**:
The Investor’s uninvested ringgit recorded on the Book, imported.
_Avoid_: wallet, account

**AUA**:
Assets under advice: the sum of Holding values for a scope at the frozen clock.
_Avoid_: AUM, house NAV

**NAV**:
Price per unit of a Fund on a given date, imported. OMNI does not calculate official NAVs.
_Avoid_: price, market data

**Source of funds**:
Cash or EPF. No third source.
_Avoid_: payment method, channel

**EPF**:
Employees Provident Fund as a source of funds for an eligible Fund.
_Avoid_: KWSP in UI copy, PRS

### Activity

**Order**:
A Subscribe, Redeem, or Switch originating in OMNI. One Switch is one Order.
_Avoid_: trade, transaction, ticket, application

**Subscribe**:
An Order that buys units of one Fund with a Source of funds.
_Avoid_: buy, purchase, top-up

**Redeem**:
An Order that sells units of one Holding.
_Avoid_: sell, withdraw, encash

**Switch**:
One Order that redeems Fund A and subscribes Fund B for the same Investor.
_Avoid_: two Orders, transfer, rebalance

**Production**:
Settled (confirmed) Subscribe amount attributed to an Adviser in a period. Redemptions are not production.
_Avoid_: sales as the ledger word, revenue, GWP

**Campaign**:
A dated contest with a qualification rule and a reward.
_Avoid_: promo, incentive

**CPD**:
Continuing professional development points toward licence renewal.
_Avoid_: training hours, CE

**Licence**:
The Adviser’s authorisation to transact, with an expiry date.
_Avoid_: CMSRL, FIMM card

**Compliance**:
The decision whether an Adviser may place a given Order for a given Investor at the frozen clock.
_Avoid_: KYC (documents on the Investor; Compliance is the gate)

**Circular**:
A house communication posted to Advisers.
_Avoid_: notification

### Legacy

**Registry**:
The simulated unit-holder core that confirms Investors and Holdings.
_Avoid_: TOMS, the database, back office

**Legacy seam**:
CSV file exchange between OMNI and the simulated estate.
_Avoid_: API to the registry, database link

**Identity directory**:
One store of Adviser IDs and Investor IDs used to verify before transact. Fail closed.
_Avoid_: AETNA, LDAP, user table

Full scenarios and invariants: [docs/domain.md](docs/domain.md).
