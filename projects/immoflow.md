# ImmoFlow · A Spring Boot foundation for a team project

**Agentic Software Engineering · TH Köln**  
Java · Spring Boot · Spring Modulith · PostgreSQL · Flyway

In our property management project, invoices and payments are closely related. A payment needs to reference an invoice, but should an invoice also need to know about payments?

I worked on the application skeleton that lets our team answer questions like this before implementing the full workflows.

## My contribution

I contributed a Spring Boot application split into **seven modules**. We kept one deployable application and made dependencies between modules explicit. I prepared the PostgreSQL setup with Flyway, the initial Spring Security configuration and a replaceable clock for testing date-sensitive rules.

I compared the implementation with our architecture decision records and prepared **seven tests across four test classes**. These are examples of what the checks cover and where their scope ends:

| Design decision | How I checked it | What still needs a separate check |
| --- | --- | --- |
| Payments can depend on invoices, not the reverse. | A module boundary test checks the declared structure. | Whether a partial payment produces the correct outstanding balance. |
| Access depends on the signed-in user. | Access tests use a simulated user. | A real sign-in from a fresh installation. |
| Document analysis can return no suggestion. | I tested the empty result from a stand-in for the document analyser. | How a user corrects a plausible but wrong suggestion. |

## Next feature work

My planned areas are **invoice handling and payment reconciliation**. One acceptance example I would use is an invoice for €100 with a €40 payment. The original invoice should still show €100, while the outstanding balance should be €60. That distinction explains why the payment module needs invoice data without making the invoice module depend on payments.

This page describes my contribution to the foundation. The feature example is a proposed test, not a reported result.

[Back to my profile](https://github.com/mustidon)
