# Dev Meeting Notes

## Project Milestones

The [official UCSC WordPress theme][2]. It will work with the forthcoming [WordPress block theming system][1] and the block editor, giving campus web authors new capabilities to manage content on their sites.
- [ ] **b.1** contains all of the **global** regions of the current WCMS sites (2/4/2022)
	- [X] Global header with logo, search, and utility links
	- [X] Global footer with fixed campus info and custom per-site links
	- [X] Site title and main nav region
	- [ ] Can be downloaded and installed by users
- [ ] **b.2** has all of the base styles configured (2/11/2022)
- [ ] **b.3** has all core blocks styled and working; *ready for users* (3/4/2022)
- [ ] **b.4** has UCSC custom blocks styled and working; incorporates feedback from users (3/31/2022)
- [ ] **b.5** sets *site editor* permissions appropriately; incorporates feedback from users


## 2022-02-02
- [ ] Jason organizing and abstracting templates and parts according to the latest block theme standards
    -  [ ] Abtract parts out and create sub-templates only when need is obvious (logo display differences between campus home and subsites)
    - [ ] Name template abstractions for widest use case
        - ✅ `header-subsite.html` rather than 
        - 🛑 `header-department.html`
- [ ] First release on 2022-02-04
- Theme release process:
    - `standard-version` locally to bump version and create/update the CHANGELOG
    - Create a zipped folder of the built theme files for WordPress users to download
    - Push to Github and include tags
    - Create a pre-release (title is the tag) and attach working build
    - Save the release (Slack will be notified 🎉)

## 2022-01-31
- [ ] Pull content creation functions from theme and include a wordpress.xml file _along with_ the theme that creates a couple of pages, posts and menus, and puts them in the correct spots in the theme. Treat this as a first-run experience for new theme users.

## 2022-01-28
- Automatic page "About this theme"
- [X] Shove footer to bottom
- [X] Remove title from home page template
- [ ] Gap in some flexed objects
- Walk through the front versus back end CSS.

## 2022-01-26
- [ ] Deployment strategy
- Patterns workflow: how do we create/customize patterns for the block editor interface
- [ ] Sample content (in a WordPress.xml file)
- [ ] Individual block theming workflow
- [ ] Capturing feedback from team and from users (web form -> GH issues AND structured issue creation)

## 2022-01-21
- [X] Development workflow added to README:
  1. Have Docker running and wp-env installed.
  2. In your themes subfolder, `gh repo clone ucsc/theme-ucsc ucsc`
  3. In the ucsc folder, `npm install && npm run build` to compile theme file
  4. `cd` to root folder and run `wp-env start`
  5. Login (`admin:password`) and navigate to <http://localhost:8888/wp-admin/import.php>

## 2022-01-18
- Whether or not to have specific home page template?
  - Not yet, but can do if it seems necessary
