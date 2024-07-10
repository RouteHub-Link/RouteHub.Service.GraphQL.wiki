## Implemented

- [x] **Auth:** Customers can login, register.
- [x] **Organization:** Customers can create, update organizations. `M2M relation with users.`
- [x] **User Invitation:** Customers can invite another person to their organization `M2M`.
- [x] **User Invitation Acceptance:** Invited persons can accept or decline invitations.
- [x] **Permissions;** Every platform and organization has special permissions. Querys and mutations are protected with directives.
- [x] **Platform:** Customers can create, update their platforms.
- [x] **Domain:** Every Platform must has a domain for deployment and link shortening with hub deployment process.
- [x] **Link:** Customers can create shortlink's with custom SEO tags and OG images.
- [x] **Crawl:** Links will be crawled by the crawl request and if user want's to recrawl can create a crawl request and monitor process in link query. Crawling process is made with colly web scraping framework. link must be validated before crawling.
- [x] **Data loaders:** Data loaders are implemented for users.
- [x] **LRU Expirable Cache:** LRU Cache is implemented for data loaders.
- [x] **Application Configuration:** Application configuration is implemented with yaml file.
- [x] **Database Migration / Seeding / Multiple Provider:** Database migration and seeding is implemented with gorm and embeded postgre / postgresql or mysql database.
- [x] **GraphQL Playground:** GraphQL playground is implemented for development and testing is also configurable.
- [x] **GraphQL Directives:** GraphQL directives are implemented for authentication, domain url check, platform and organization permissions.
- [x] **GraphQL Relay:** GraphQL Relay is implemented for pagination and filtering purposes. `Link Conncetion.`
- [x] **Service Container:** Service container is implemented for accessing services in resolvers.
- [x] **Data Access Layer:** Data access layer is implemented for accessing database models in services.
- [x] **Data Loader Services;** Data loader services are implemented for accessing data loaders in services.
- [x] **Custom Url Validation with Configuration:** For url validation we created a custom validation package with custimizable configuration. [RouteHub-Link/DomainUtils/validator](https://pkg.go.dev/github.com/RouteHub-Link/DomainUtils/validator)
- [x] **Crawler Queing:** Queing for crawling is not implemented. not needed for now. we have a queue for validation and that's enough for now.
- [x] **Validation Queue:** Validation queue is implemented for validating links. You can monitor it with asynqmon also validation process immediately starts after link creation. [DomainUtils Usage Serving Modes](https://github.com/RouteHub-Link/DomainUtils?tab=readme-ov-file#usage)
- [x] **Link Pinning;** Link pinning for home page of platform is not implemented.
- [x] **Domain Ownership Verification:** Domain verification is not implemented.

## Not Implemented

- [ ] **User Verification:** User verification is not implemented.
- [ ] **Analytics:** Link analytics are not implemented.
- [ ] **Deployments:** Platform Deployments are not implemented.
- [ ] **Platform Redirection Templates:** Platform redirection page html templates are not implemented.
- [ ] **JWT RSA:** JWT RSA is not implemented.
- [ ] **Super Admin:** Super admin is not implemented. Some querys is not protected with directives.
- [ ] **File Upload:** File upload is not implemented for og image uploads.