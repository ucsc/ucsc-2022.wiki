# Dev Meeting Notes

## 2022-02-02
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
