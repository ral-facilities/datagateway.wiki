Below is a full reference for what each setting you can set for DataGateway in the various `[plugin-name]-settings.json` files.

You can also reference the Typescript type of the settings files here: [dataview](https://github.com/ral-facilities/datagateway/blob/develop/packages/datagateway-dataview/src/settings.ts#L4), [download](https://github.com/ral-facilities/datagateway/blob/develop/packages/datagateway-download/src/ConfigProvider.tsx#L5), [search](https://github.com/ral-facilities/datagateway/blob/develop/packages/datagateway-search/src/settings.ts#L3)

### Common across all plugins

- `facilityName`: Required, a string which corresponds to the ICAT Facility entity name, e.g. `ISIS`, `DLS`
- `apiUrl`: Required, a string pointing to the relevant `datagateway-api` instance. e.g. `https://example.com/datagateway-api`
- `downloadApiUrl`: Required, a string pointing to the relevant `datagateway-download-api` instance. e.g. `https://example.com/topcat`
- `idsUrl`: Required, a string pointing to the relevant `ids.server` instance. e.g. `https://example.com/ids`. Note that this is only really currently used by ISIS direct download at the moment, so if not using these features then can be an arbitrary value. Will probably be refactored in the future.
- `icatUrl`: Required, a string pointing to the relevant `icat.server` instance. e.g. `https://example.com/icat`. Technically only required by search at the moment, but placing it here as it's a required setting there.
- `routes`: Required, the relevant plugin routes you want to expose to SciGateway. It's a list of objects. In most instances just copying this value from the example settings file is suffcient.
  - `section`: Required, a string which indicates which section header of the SciGateway sidebar this link should be places
  - `link`: Required, a string which indicates the path this link should link to, e.g. `/download`. Note this acts as the primary key
  - `displayName`: Required, a string which indicates what the link text will be
  - `order`: Required, a number which indicates in which order should this link appear in the sidebar.
  - `admin`: Optional, a boolean representing should this route only be accessible to admins and should show in the admin panel. Note all these routes should begin with `/admin`, so e.g. `/admin/{your_route}`
  - `hideFromMenu`: Optional, a boolean indicating whether this link should not be displayed to the user. Since the routes config configures both the sidebar and tells SGW which routes map to which plugin, if you have a route that needs routing but doesn't make sense to display in the sidebar, you should set this to true. An example is the DOI redirect route for ISIS.
  - `unauthorised`: Optional, a boolean which tells SciGateway that login is not required for this route
- `helpSteps`: Optional, configures the tour component in SciGateway. Just use the default config found in the example file
- `pluginHost`: Optional, useful if static assets need to know where the plugin is hosted, but mostly just leave unset and this is set by Docker, plus it's not used at the moment
- `queryRetries`: Optional, controls the query retries feature of tanstack query. A number means it will retry that many times, undefined leaves it at the library default of 3. Set to 0 to disable retries.

### datagateway-dataview

- `anonUserName`: Optional, a string to represent which user is considered anonymous. `anon/anon` is the default value if this isn't defined.
- `features`: Optional, Object containing various feature switch booleans
  - `disableAnonDownload`: Optional, boolean which controls whether anon users can access download features
  - `disableSelectAll`: Optional, boolean which controls if select all checkboxes are displayed
  - `disableContributors`: Optional, boolean which controls if DOI Contributors can be added to user defined DOIs
- `facilityImageURL`: Optional, path to custom facility image URL to show on the DGW homepage.
- `landingPageLogo`: Optional, either 'STFC', 'DLS' or a path to a custom logo link, controls the logo on the landing page header. `undefined` for no logo
- `breadcrumbs`: Optional, described here: [https://github.com/ral-facilities/scigateway/wiki/Datagateway-Dataview#breadcrumb-settings](https://github.com/ral-facilities/scigateway/wiki/Datagateway-Dataview#breadcrumb-settings)
- `PIRole`: Optional, defaults to `PI`, regex for what roles are considered Principal Investigators.
- `localContactRole`: Optional, defaults to `local_contact|DataCollector`, regex for what roles are considered Local Contacts.
- `doiMinterUrl`: Optional, a string pointing to the relevant `icat-doi-minter-api` instance. e.g. `https://example.com/doi-minter`. This is required if you want to enable DOI minting related functionality
- `dataCiteUrl`: Optional, a string pointing to the relevant  DataCite REST api instance. This is required if you want to enable DOI minting related functionality. This should point to either test datacite (`https://api.test.datacite.org/`) or real datacite (`https://api.datacite.org/`)
- `doiHandleUrl`: Optional, a string denoting what to prefix plain DOI (`10.XXXX/YYYYYY`) with to create DOI links. Defaults to `https://doi.org`.
- `bioportalUrl`: Optional, a string pointing to the relevant BioPortal API instance. Note that this often needs to be your own machine that you set up a reverse proxy to the BioPortal API as the BioPortal API requires an API key to be provided.
- `rorApiUrl`: Optional, a string pointing to the relevant  ROR REST api instance. You need to set this to `https://ror.org` if you're using DOI minting features.

### datagateway-download

- `fileCountMax`: Optional, a number of datafiles you want to limit carts to have
- `totalSizeMax`: Optional, a number in bytes of datafile volume you want to limit carts to have
- `uiFeatures`: Optional, Object containing various feature switch booleans
  - `downloadProgress`: Optional, boolean which controls whether progress bars are utilised by the relevant IDSes and so whether to display them
  - `disableContributors`: Optional, boolean which controls if DOI Contributors can be added to user defined DOIs
- `localContactRole`: Optional, defaults to `local_contact|DataCollector`, regex for what roles are considered Local Contacts.
- `doiMinterUrl`: Optional, a string pointing to the relevant `icat-doi-minter-api` instance. e.g. `https://example.com/doi-minter`. This is required if you want to enable DOI minting related functionality
- `dataCiteUrl`: Optional, a string pointing to the relevant  DataCite REST api instance. This is required if you want to enable DOI minting related functionality. This should point to either test datacite (`https://api.test.datacite.org/`) or real datacite (`https://api.datacite.org/`)
- `doiHandleUrl`: Optional, a string denoting what to prefix plain DOI (`10.XXXX/YYYYYY`) with to create DOI links. Defaults to `https://doi.org`.
- `bioportalUrl`: Optional, a string pointing to the relevant BioPortal API instance. Note that this often needs to be your own machine that you set up a reverse proxy to the BioPortal API as the BioPortal API requires an API key to be provided.
- `rorApiUrl`: Optional, a string pointing to the relevant  ROR REST api instance. You need to set this to `https://ror.org` if you're using DOI minting features.

### datagateway-search

- `searchableEntities`: Optional, a list of `Datafile`, `Dataset` and `Investigation` - controls which entities can be searched. e.g. `["Investigation"]` means only investigations are searchable. Defaults to all 3 searchable.
- `minNumResults`: Optional, a number passed to the lucene search indicating the minimum number of results you want to be returned. Defaults to 10
- `maxNumResults`: Optional, a number passed to the lucene search indicating the maximum number of results you want to be returned. Defaults to 100
- `anonUserName`: Optional, a string to represent which user is considered anonymous. `anon/anon` is the default value if this isn't defined.
- `features`: Optional, Object containing various feature switch booleans
  - `disableAnonDownload`: Optional, boolean which controls whether anon users can access download features
  - `disableSelectAll`: Optional, boolean which controls if select all checkboxes are displayed
  - `disableContributors`: Optional, boolean which controls if DOI Contributors can be added to user defined DOIs
- `doiHandleUrl`: Optional, a string denoting what to prefix plain DOI (`10.XXXX/YYYYYY`) with to create DOI links. Defaults to `https://doi.org`
