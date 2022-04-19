## 1. Launch on WordPress v5.8 with Gutenberg plugin

Date: 2022-03-11

### Status

Accepted

### Context

CampusPress is currently running WordPress version 5.8.x. They plan to upgrade to v5.9 in the summer of 2022.

- #### Analysis

  To enable the theme editor and some of the v5.9 features we're developing for, we need to build the theme for v5.8 with the Gutenberg plugin enabled.

- #### Desired End State

  Seemlessly transition to WordPress 5.9 and support it's native theme editor features.

- #### The following options were considered

  - We asked CampusPress to upgrade our network to 5.9. They indicated it was not possible before they are ready to upgrade the rest of their networks.

### Decision

We will launch the theme for WordPress 5.8 and have the Gutenberg plugin enabled on our CampusPress networks.

### Consequences

Some differences exist between the theme editor in v5.9 and the v5.8 configuration described above. We've run into a couple of small issues. We will need to test the theme throroughly before our networks are upgraded to 5.9.

****

## 2. Use one Google Analytics tracking code on every site

Date: 2022-03-21

### Status

Proposed and testing

### Context

All of our current sites use the Google Analytics Universal Analytics tag to track statistics. Site owners are given access to the Google Analytics dashboard to see their traffic reports. Each site has a custom filter and view based on their \*.ucsc.edu domain name.

Universal Analytics tags will stop collecting site data in 2023. Google Analytics 4 (GA4) is replacing the UA tag.

- #### Analysis

  - While every site owner has access to a GA dashboard, we regularly hear from clients that they struggle to understand their site traffic and don't use GA.
  - The move to GA4 presents an opportunity to change our analytics configuration.
  - Google Tag Manager lets us use both tags at the same time, for a smooth transition.
  - Traffic research for all \*.ucsc.edu websites is difficult and requires moving across multiple profiles and views in the GA dashboard.

- #### Desired End State

  - GA4 is implemented in one reporting dashboard with the ability for users to filter data and generate reports based on their site. Additionally, site by site comparisons are easy because data from every site is available in one reporting dashboard.
  - Comprehensive statistics for \*.ucsc.edu sites is easier and possible for all users.

- #### The following options were considered
  - Consider another statistics provider? Fathom Analytics?

### Decision

### Consequences

- Site admins will need to be taught the new setup and shown how to run reports in the GA4 dashboard.
- Long-term traffic comparisions will require site admins to move between the GA4 dashboard and the old UA dashboards. However, this consequence is inevitable since UA will stop collecting data in 2023.


****

## 3. Prevent theme editor access for site admins

Date: 2022-03-24

### Status

Accepted

### Context

The site editor in WordPress 5.9 allows site admins to modify their site theme templates using a block editor interface. Theme modifications are stored **locally** in the site's database.

- #### Analysis

  In our testing we found:

  - Local theme changes take precedence over theme file changes. If we update the theme files and release them to a site, the updates won't take effect on the site because of a local theme edit.
  - If the site owner clears their local theme edits so an updated theme file can take effect on their site, they lose ALL customizations they made to that file.

  In short, allowing site owners to make local theme modifications prevents us from updating their theme template files in future releases of the theme.

- #### Desired End State

  Theme updates provided to the network through official releases _must_ take precendence over local theme edits made by site admins. Theme updates may include accessibility improvements, usability improvements, branding updates, and new features enabled by WordPress core.

- #### The following options were considered

  We tested a local theme update followed by a code update to a theme file. The code update was ignored in favor of the local theme edit. No other options are available to mitigate this issue.

### Decision

Site admins will not be allowed to use the theme editor until there is a mechanism in WordPress core to update the theme and keep local edits.

### Consequences

- Pages with areas for customization, like news home pages (right column widgets), need to be created ahead of time for new sites and included in the site template we copy for new sites.


****

## 4. Use Advanced Custom Fields Pro to add common post metadata fields

Date: 2022-03-31

### Status

Proposed and testing

### Context

Our WCMS news articles have metadata fields such as subhead and byline that do not map to existing fields in a typical WordPress post. We can use native WordPress metadata fields to add this information to a post, but we cannot create those fields programatically and they are awkward to find in the editor despite being commonly-used and generally added along side the post title.

- #### Analysis

  In our testing we found:

  - WordPress core custom fields are not visible by default in the editor. You need to turn them on before they are visible to the content author.
  - The fact that they are hidden by default seems to indicate their future may be in doubt.
  - Advanced Custom Fields (ACF) is a well-known, well-supported plugin used to add rich fields to WordPress posts and pages.
  - The pro version of ACF allows fields and their settings to be synced to text files within a theme and imported when that theme is used on another site. This gives us a reliable mechanism for managing custom metadata fields across sites.
  - The pro version of ACF is available on CampusPress.

- #### Desired End State

  Post (news article) metadata fields we have in WCMS now are available in WordPress. They are easy to find and easy to use. We can manage them as we manage other elements of the theme. And site admins or content managers cannot delete them or modify the preconfigured fields.

- ### The following options were considered

  We tested WordPress core custom fields. We discovered that they need to be created on a site-by-site basis, and that the interface to add custom fields to a post was hidden by default. Additionally, we noted that the placement of the custom fields interface is separated from the block editor interface and not intuitive to find or use given the nature of the metadata fields we need.

### Decision

We are still testing this decision, but given the alternatives, it seems like we will use Advanced Custom Fields Pro to manage and synchronize metadata fields across our WordPress sites.

### Consequences

- Sites _outside_ of CampusPress that intend to use the UCSC theme will also need to [pay for Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/#pricing-table).
- Should we ever choose to leave the CampusPress platform, we will need to pay for ACF Pro.
- We will need to devote resources to testing the theme when there is an update to the Advanced Custom Fields Pro plugin.

