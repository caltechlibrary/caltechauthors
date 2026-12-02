# Action items

- [ ] **Harden the record pages' MathJax** (found 2026-10-27 in the irdmtools `doi2rdm` render check; evidence and reasoning in kb observation 557 and `irdmtools/DR-0005`). The pages load MathJax 3.2.2 `tex-mml-chtml.js` (`THEME_MATHJAX_CDN` in `invenio.cfg`) with the upstream `invenio_theme` inline config `inlineMath: [['$','$'], ['\\(','\\)']]` and no `packages`. That bundle preloads `require`, `autoload`, `newcommand` and `configmacros`, and its autoload maps `\href`, `\class`, `\style` and `\cssId` to the html extension, so those commands work in any text between `\(` and `\)` or `$` and `$`, including a depositor's description. `$` is also an inline delimiter, so two dollar signs in a title or description (for example a CrossRef book review title with `$115 (hb), $39.50 (pb)`) turn the text between them into math. Nothing changed yet; not tested.
  - Suggested: override `invenio_theme/templates/semantic-ui/invenio_theme/page.html` (lines 116-125 in the installed package) in `templates/semantic-ui/invenio_theme/` so the inline config is `{ tex: { inlineMath: [['\\(', '\\)']], packages: {'[-]': ['require', 'autoload', 'newcommand', 'configmacros']} } }`, and drop the dead `?config=TeX-AMS-MML_HTMLorMML` query from `THEME_MATHJAX_CDN` (MathJax 2 syntax, ignored by version 3).
  - Check first that no existing record relies on `$...$` math, and keep the copied template in step with every `invenio-theme` upgrade. The same applies to CaltechTHESIS if it shares the template.
  - Changes to `main` go through a PR with Tom's sign-off; this item lives on the `rsdoiel` branch.

## GitHub

- [ ] issue #8 Run report on duplicate DOIs and fix
      Report is finished. Now that we can support multiple records with the same DOI, this isn't critical
- [ ] issue #10 Normalize CaltechDATA links to DOIs
      data.caltech.edu links should be replaces by DOIs
- [ ] issue #16 Add jstor to idutils and add as identifier type
- [ ] issue #18 Enable shibboleth
- [ ] issue #22 Add PMCID to search results and/or feeds
      To make it easier to check for compliance
- [ ] issue #24 Add first and last name to admin users
- [ ] issue #29 Records to manually migrate
      https://authors.library.caltech.edu/107807/ - split versions and adjust authors per version
      https://authors.library.caltech.edu/41111/ - Move contributor author with type "panelist"
- [ ] issue #31 Remove  "version" text
      The Version label in the right hand panel is confusing. Once we can upgrade to a newer RDM version, create a branch of invenio-rdm-records and modify https://github.com/inveniosoftware/invenio-app-rdm/blob/342c9b04ac13177feb0454224da20f6edbe5c3ad/invenio_app_rdm/theme/assets/semantic-ui/js/invenio_app_rdm/landing_page/RecordVersionsList.js#L33
- [ ] issue #32 Automation for creating template records
      Have a small interface on apps, with a button that would create a record in CaltechAUTHORS user buffer depending on a set template. Example - patents.
- [ ] issue #36 ISBN not supported in citation
      Chicago doesn't include ISBN in citation
- [ ] issue #37 Conference details not supported in citation
      Chicago doesn't include conference name or location in citation

      IEEE does a better job here
- [ ] issue #38 citation: missing issue weirdness
      In Chicago if issue field is blank, do not insert month from publication date
- [ ] issue #40 Add resolver and patent number to citation
- [ ] issue #42 OSTI identifier linking
      OSTI identifiers should link to [https://www.osti.gov/pages/biblio/](https://www.osti.gov/pages/biblio/1833710)
- [ ] issue #43 Build support for email notifications, based on comment mentions
- [ ] issue #47 Remove facets and action buttons in review screen
- [ ] issue #49 Support custom DOI prefixes
      User should be able to select the DOI prefix they want to use (or have it set by submitting to a community)
- [ ] issue #50 fix names updates
      The names vocabulary update doesn't correctly de-duplicate entries, since we have both orcids and clpid identifiers. This needs to be fixed to we can accurately update entries.
- [ ] issue #52 Close custom field sections by default
      Needs support from InvenioRDM team here https://github.com/inveniosoftware/invenio-app-rdm/issues/2325
- [ ] issue #55 Can search facets be expanded by default?
- [ ] issue #65 New upload button on home page community section should only show up for logged-in users
- [ ] issue #67 Change requests to Queue
- [ ] issue #69 Grant numbers are hard to read
      Grant numbers are oddly styled in a box that makes them hard to read. Example: https://authors.caltechlibrary.dev/records/mvwyn-fnf79
- [ ] issue #78 Open up permission for library staff to edit files and edit DOIs
- [ ] issue #79 Change default items in queue search to 50
- [ ] issue #80 Change Opened to Created on queue submissions
      Ideally we can show the specific date instead of time since
- [ ] issue #81 Communities shouldn't show up on landing page
- [ ] issue #84 Make sure to re-run import to pick up format description
      I've added the format description in https://github.com/caltechlibrary/irdmtools/commit/61b11c26e04dcb5e239604a23341ba3695c1b50c#diff-17bd491733c38ca520bf8b916adfaa9a5d2994f6a674f10abd67b5f2e542dba4

      This needs to be added when we do the bulk metadata update along with https://github.com/caltechlibrary/caltechauthors/issues/83
- [ ] issue #85 Fix patents
      https://authors.library.caltech.edu/records/t383f-v8z11
- [ ] issue #86 Remove valid_user versions
      I'm pretty sure value_user versions can be removed, since there is already a metadata-only record. Check a couple more examples before implementing.

      Example: https://authors.library.caltech.edu/records/tdqc7-4ch58
- [ ] issue #88 Set default search by publication date
      Publication date added, but default search type setting doesn't work. Also need to add to communities search
- [ ] issue #89 Author name shouldn't update from vocabulary
      When there are values in the name field, they shouldn't be replaced
- [ ] issue #91 Add custom funder for caltech divisions
      Try Modified ROR
- [ ] issue #92 Fix title
      https://github.com/inveniosoftware/invenio-rdm-records/issues/1503
- [ ] issue #93 Reload item type based on CrossRef
      Anywhere where CrossRef uses  "proceedings-article" automatically change type to 

      resource_type: {
      id: "conference-paper"
- [ ] issue #94 Migrate restricted records
      Eprints records owned by 'retracted' and 'removed' users need to be migrated, ensuring that all records are restricted.
- [ ] issue #100 Jump past authors
      In edit mode add link to jump past the authors (for very long publication lists) https://authors.library.caltech.edu/records/8fg6v-q7s21
- [ ] issue #102 Sort order of relation types
      Reorder relation types by 

      Is Featured In
      Is Supplemented By
      Is Published In
      Is Corrected By
      Is Correction Of
      Is Derived From
      Is Source Of
      Is New Version Of
      Is Previous Version Of

      The rest should be ordered so that they show up in “alpha-order” but ignoring the beginning “Is” or “Has” so that the pairs line up next to each other
- [ ] issue #107 Bibtex export
      Needs fixing, including journal info.
- [ ] issue #108 Move search guide to top of results page above facets
      This is going to require adding an overridable tag to https://github.com/inveniosoftware/invenio-search-ui/blob/master/invenio_search_ui/assets/semantic-ui/js/invenio_search_ui/components/common/facets.js ContribSearchAppFacets, integrating into repo, and then overriding. Alternative it to make the change directly in the core.
- [ ] issue #113 Map featured in metadata from eprints
      Either map to new resource type for top 5 (as defined by George), or to description field.
- [ ] issue #114 Check campus restricted records
      Make sure they have a link back to the content
- [ ] issue #117 Review NginX logs for people calling Eprints API for website content integration
      Review the NginX logs for RDM authors to find the EPrint references that re being called. The logged URL will be for something like `https://authors.library.caltech.edu/cgi/jsview`. Here's an example of the code people are using in campus webpages.  We need to report to figure out who to reach out too to correct this on their end (e.g. they should be using RDM's JSON API or feeds).

      ```
      <script type="text/javascript" src="https://authors.library.caltech.edu/cgi/jsview?view=group&id=Caltech_Center_for_Environmental_Microbial_Interactions_=28CEMI=29"></script>
      ```
- [ ] issue #120 Add stats dates and matomo info to statistics help page
- [ ] issue #121 Add UI element for clipd
      Should like to search results and/or feeds to highlight that we're tracking information about this person
- [ ] issue #122 Check support for custom affiliation names and repeats
      RDM should be able to both custom affiliation names and repeat affiliations with the same ROR, but probably doesn't

      Example 10.1126/sciadv.ado6240
- [ ] issue #124 Migrates shelves content from http://jimbeck.caltech.edu/publications_bayesian.html
      Add topics as subjects
- [ ] issue #127 Clean up subjects
      We should at least split by comma https://authors.library.caltech.edu/records/sfhkg-s9j41
- [ ] issue #128 Transfer classification codes
      Classification codes should be mapped to their actual words and then transferred to subjects https://authors.caltech.edu/116782/

      Or maybe just create a custom field and copy over the text.
- [ ] issue #131 Clean up blank award titles
      Wherever these is a space, get rid of it.
- [ ] issue #137 legacy "public" versions
      We should probably change the "public" version tag. Maybe "Published" or pull from the version in the restricted record version. https://authors.library.caltech.edu/records/139kq-f2r34
- [ ] issue #138 Load eprints dates for inpress content
      from report in https://github.com/caltechlibrary/eprint_sql_reporting/issues/1
- [ ] issue #139 Need to be able to manually set is_latest
      For record https://authors.library.caltech.edu/records/y1z6h-gqc59 where we want to take the first version and make it visible, we need to be able to manually set is_latest
- [ ] issue #140 Add technical report csl serializer
      resource type "publication-technicalnote" and "publication-report" should use "type": "report" (this is a resource type vocabulary update)

      Our implementation should map from our custom fields to
      "number": "1986:5208",
      "collection-title": "Computer Science Technical Reports",

      Example record with good metadata https://authors.library.caltech.edu/records/93ppn-7eh88
- [ ] issue #141 Map technical report series and number from resolver identifier
      This impacts collections that were migrated into eprints like the computer science technical reports

      Extract out the series name and number from the resolver and put into custom fields. A record with correct metadata is https://authors.library.caltech.edu/records/93ppn-7eh88. One that is missing is https://authors.library.caltech.edu/records/99gpd-5kg37
- [ ] issue #143 DOI search failure
      Searching by DOI returns no results: https://newauthors.caltechlibrary.dev/search?q=%2210.1126%2Fsciadv.ado6240%22&l=list&p=1&s=10&sort=bestmatch

      Adding the field path shows the item is present. https://newauthors.caltechlibrary.dev/search?q=pids.doi.identifier%3A%2210.1126%2Fsciadv.ado6240%22&l=list&p=1&s=10&sort=bestmatch
- [ ] issue #144 Readcube link urls
      aren't hyperlinked anymore https://authors.library.caltech.edu/records/xjdhn-d5k58
- [ ] issue #145 Remove links from non-caltech group custom metadata fields
      Should be in one of the branches
- [ ] issue #146 Allow DOI minting for existing records without DOIs
- [ ] issue #147 Update groups automatically from COLD
      Ideally a custom job
- [ ] issue #148 Fix 404 issues from Eprints
      All 171 unique clean 404 URLs:

        [1x] https://calteches.library.caltech.edu/4926/
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4931/
        [1x] https://calteches.library.caltech.edu/4551/2/Obituaries.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4551/
        [1x] https://calteches.library.caltech.edu/4000/1/ed.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4000/
        [1x] https://calteches.library.caltech.edu/679/Speed.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/679/
        [1x] https://calteches.library.caltech.edu/3689/1/SURF.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3689/
        [1x] https://calteches.library.caltech.edu/664/2/SURF.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/664/
        [1x] https://calteches.library.caltech.edu/3614/1/andom.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3614/
        [1x] https://calteches.library.caltech.edu/3583/1/andom.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3583/
        [1x] https://calteches.library.caltech.edu/3579/1/ann.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3579/
        [1x] https://calteches.library.caltech.edu/3578/1/ees.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3578/
        [1x] https://calteches.library.caltech.edu/3088/1/speaking.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3088/
        [1x] https://calteches.library.caltech.edu/361/01/speaking.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/361/
        [1x] https://calteches.library.caltech.edu/3017/1/tters.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3017/
        [1x] https://calteches.library.caltech.edu/35/Letters.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/35/
        [1x] https://calteches.library.caltech.edu/1579/1/FacultyPortrait.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/1579/
        [1x] https://calteches.library.caltech.edu/1519/1/MountWilson.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/1519/
        [1x] https://calteches.library.caltech.edu/660/2/MountWilson.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/660/
        [1x] calteches.library.caltech.edu/40/2/FacultyPortrait.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/40/
        [1x] calteches.library.caltech.edu/40/2/FacultyPortrait.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/40/
        [1x] https://calteches.library.caltech.edu/1461/1/ks.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/1461/
        [1x] https://calteches.library.caltech.edu/1176/1/Missile.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/1176/
        [1x] https://calteches.library.caltech.edu/1182/1/lsraelsen.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/1182/
        [1x] https://calteches.library.caltech.edu/1146/1/themonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/1146/
        [1x] https://calteches.library.caltech.edu/654/2/Missile.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/654/
        [1x] https://calteches.library.caltech.edu/654/2/lsraelsen.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/654/
        [1x] https://calteches.library.caltech.edu/874/1/Earth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/874/
        [1x] https://calteches.library.caltech.edu/906/1/rophysics.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/906/
        [1x] https://calteches.library.caltech.edu/634/2/Earth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/634/
        [1x] https://calteches.library.caltech.edu/638/Astrophysics.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/638/
        [1x] https://calteches.library.caltech.edu/848/1/lumni.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/848/
        [1x] https://calteches.library.caltech.edu/847/1/ITNews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/847/
        [1x] https://calteches.library.caltech.edu/4220/1/insey.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4220/
        [1x] https://calteches.library.caltech.edu/4251/1/atson.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4251/
        [1x] https://calteches.library.caltech.edu/4248/1/lumni.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4248/
        [1x] https://calteches.library.caltech.edu/4243/1/lumni.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4243/
        [1x] https://calteches.library.caltech.edu/4181/1/lumni.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4181/
        [1x] https://calteches.library.caltech.edu/4212/1/yropoulos.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4212/
        [1x] https://calteches.library.caltech.edu/4180/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4180/
        [1x] https://calteches.library.caltech.edu/4215/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4215/
        [1x] https://calteches.library.caltech.edu/4205/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4205/
        [1x] https://calteches.library.caltech.edu/4229/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4229/
        [1x] https://calteches.library.caltech.edu/4199/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4199/
        [1x] https://calteches.library.caltech.edu/4236/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4236/
        [1x] https://calteches.library.caltech.edu/4186/1/ITnews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4186/
        [1x] https://calteches.library.caltech.edu/4234/1/tock.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4234/
        [1x] https://calteches.library.caltech.edu/4206/1/eninService.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4206/
        [1x] https://calteches.library.caltech.edu/4225/1/orant.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4225/
        [1x] https://calteches.library.caltech.edu/4228/1/elch.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4228/
        [1x] https://calteches.library.caltech.edu/4204/1/aul.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4204/
        [1x] https://calteches.library.caltech.edu/4232/1/layton.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4232/
        [1x] https://calteches.library.caltech.edu/4238/1/napp.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4238/
        [1x] https://calteches.library.caltech.edu/4221/1/eythum.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4221/
        [1x] https://calteches.library.caltech.edu/4233/1/arrett.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4233/
        [1x] https://calteches.library.caltech.edu/4245/1/arrar.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4245/
        [1x] https://calteches.library.caltech.edu/4209/1/ray.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4209/
        [1x] https://calteches.library.caltech.edu/4179/1/orensen.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4179/
        [1x] https://calteches.library.caltech.edu/4210/1/ombs.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4210/
        [1x] https://calteches.library.caltech.edu/4219/1/arge.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4219/
        [1x] https://calteches.library.caltech.edu/4178/1/ent.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4178/
        [1x] https://calteches.library.caltech.edu/4188/1/ellers.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4188/
        [1x] https://calteches.library.caltech.edu/4213/1/illikan.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4213/
        [1x] https://calteches.library.caltech.edu/4198/1/avis.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4198/
        [1x] https://calteches.library.caltech.edu/4227/1/anning.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4227/
        [1x] https://calteches.library.caltech.edu/4202/1/yropoulos.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4202/
        [1x] https://calteches.library.caltech.edu/4190/1/iegand.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4190/
        [1x] https://calteches.library.caltech.edu/4240/1/ngham.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4240/
        [1x] https://calteches.library.caltech.edu/4218/1/mre.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4218/
        [1x] https://calteches.library.caltech.edu/4183/1/hemonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4183/
        [1x] https://calteches.library.caltech.edu/4201/1/hemonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4201/
        [1x] https://calteches.library.caltech.edu/4231/1/hemonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4231/
        [1x] https://calteches.library.caltech.edu/4250/1/hemonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4250/
        [1x] https://calteches.library.caltech.edu/4223/1/heMonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4223/
        [1x] https://calteches.library.caltech.edu/4217/1/hismonth.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4217/
        [1x] https://calteches.library.caltech.edu/4214/1/rown.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4214/
        [1x] https://calteches.library.caltech.edu/4189/1/righouse.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4189/
        [1x] https://calteches.library.caltech.edu/4208/1/homas.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4208/
        [1x] https://calteches.library.caltech.edu/4244/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4244/
        [1x] https://calteches.library.caltech.edu/4249/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4249/
        [1x] https://calteches.library.caltech.edu/4187/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4187/
        [1x] https://calteches.library.caltech.edu/4237/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4237/
        [1x] https://calteches.library.caltech.edu/4230/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4230/
        [1x] https://calteches.library.caltech.edu/4222/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4222/
        [1x] https://calteches.library.caltech.edu/4216/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4216/
        [1x] https://calteches.library.caltech.edu/4207/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4207/
        [1x] https://calteches.library.caltech.edu/4200/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4200/
        [1x] https://calteches.library.caltech.edu/4182/1/ersonals.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4182/
        [1x] https://calteches.library.caltech.edu/4211/1/mster.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4211/
        [1x] https://calteches.library.caltech.edu/4197/1/eeling.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4197/
        [1x] https://calteches.library.caltech.edu/4246/1/oung.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4246/
        [1x] https://calteches.library.caltech.edu/4252/1/oung.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4252/
        [1x] https://calteches.library.caltech.edu/4241/1/instein.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4241/
        [1x] https://calteches.library.caltech.edu/4239/1/anoni.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4239/
        [1x] https://calteches.library.caltech.edu/4185/1/urry.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4185/
        [1x] https://calteches.library.caltech.edu/4203/1/inder.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4203/
        [1x] https://calteches.library.caltech.edu/4247/1/urt.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4247/
        [1x] https://calteches.library.caltech.edu/4235/1/illikan.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4235/
        [1x] https://calteches.library.caltech.edu/4177/1/eysey.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4177/
        [1x] https://calteches.library.caltech.edu/4184/1/tamm.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4184/
        [1x] https://calteches.library.caltech.edu/4226/1/eysey.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/4226/
        [1x] https://calteches.library.caltech.edu/3513/1/ar.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3513/
        [1x] https://calteches.library.caltech.edu/3512/1/ootball.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3512/
        [1x] https://calteches.library.caltech.edu/3522/1/ontributors.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3522/
        [1x] https://calteches.library.caltech.edu/3523/1/ickering.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3523/
        [1x] https://calteches.library.caltech.edu/3506/1/ditorscol.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3506/
        [1x] https://calteches.library.caltech.edu/3514/1/ditorial.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3514/
        [1x] https://calteches.library.caltech.edu/3516/1/ictory.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3516/
        [1x] https://calteches.library.caltech.edu/3515/1/ouston.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3515/
        [1x] https://calteches.library.caltech.edu/3511/1/tantonresigns.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3511/
        [1x] https://calteches.library.caltech.edu/3527/1/ough.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3527/
        [1x] https://calteches.library.caltech.edu/3529/1/homas.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3529/
        [1x] https://calteches.library.caltech.edu/3531/1/eythum.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3531/
        [1x] https://calteches.library.caltech.edu/3517/1/ookreview.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3517/
        [1x] https://calteches.library.caltech.edu/3530/1/ews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3530/
        [1x] https://calteches.library.caltech.edu/3508/1/ews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3508/
        [1x] https://calteches.library.caltech.edu/3519/1/ews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3519/
        [1x] https://calteches.library.caltech.edu/3528/1/finterest.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3528/
        [1x] https://calteches.library.caltech.edu/3507/1/finterest.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3507/
        [1x] https://calteches.library.caltech.edu/3518/1/finterest.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3518/
        [1x] https://calteches.library.caltech.edu/3520/1/ilson.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3520/
        [1x] https://calteches.library.caltech.edu/3521/1/nderson.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3521/
        [1x] https://calteches.library.caltech.edu/3510/1/icroscope.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3510/
        [1x] https://calteches.library.caltech.edu/3509/1/ewett.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3509/
        [1x] https://calteches.library.caltech.edu/3525/1/oward.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3525/
        [1x] https://calteches.library.caltech.edu/3524/1/terling.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3524/
        [1x] https://calteches.library.caltech.edu/3503/1/inney.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3503/
        [1x] https://calteches.library.caltech.edu/3146/1/lumseminar.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3146/
        [1x] https://calteches.library.caltech.edu/3141/1/ews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3141/
        [1x] https://calteches.library.caltech.edu/74/1/alumseminar.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/74/
        [1x] https://calteches.library.caltech.edu/3125/1/orn.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3125/
        [1x] https://calteches.library.caltech.edu/3119/1/eninwhite.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3119/
        [1x] https://calteches.library.caltech.edu/3120/1/rustees.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3120/
        [1x] https://calteches.library.caltech.edu/3123/1/illikan.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3123/
        [1x] https://calteches.library.caltech.edu/3126/1/uskirk.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3126/
        [1x] https://calteches.library.caltech.edu/3127/1/ewsnotes.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3127/
        [1x] https://calteches.library.caltech.edu/3122/1/ews.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3122/
        [1x] https://calteches.library.caltech.edu/3121/1/finterest.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3121/
        [1x] https://calteches.library.caltech.edu/3118/1/residentmess.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/3118/
        [1x] https://calteches.library.caltech.edu/44/2/templateimages/topstory2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/44/2/1980Contents.html
        [1x] https://calteches.library.caltech.edu/44/2/templateimages/ctnhome2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/44/2/1980Contents.html
        [1x] https://calteches.library.caltech.edu/44/2/templateimages/atcaltech2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/44/2/1980Contents.html
        [1x] https://calteches.library.caltech.edu/44/2/templateimages/caltech2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/44/2/1980Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/templateimages/topstory2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/templateimages/ctnhome2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/templateimages/atcaltech2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/templateimages/caltech2.gif
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960Books.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960Space.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960Y.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960Bottom.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960ObitBG.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960ObitJRM.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960Alumni.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/47/2/1960Personals.htm
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/47/2/1960Contents.html
        [1x] https://calteches.library.caltech.edu/660/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/660/2/Contents.html
        [1x] https://calteches.library.caltech.edu/659/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/659/2/Contents.html
        [1x] https://calteches.library.caltech.edu/657/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/657/2/Contents.html
        [1x] https://calteches.library.caltech.edu/658/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/658/2/Contents.html
        [1x] https://calteches.library.caltech.edu/656/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/656/2/Contents.html
        [1x] https://calteches.library.caltech.edu/654/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/654/2/Contents.html
        [1x] https://calteches.library.caltech.edu/655/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/655/2/Contents.html
        [1x] https://calteches.library.caltech.edu/653/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/653/2/Contents.html
        [1x] https://calteches.library.caltech.edu/652/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/652/2/Contents.html
        [1x] https://calteches.library.caltech.edu/643/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/643/2/Contents.html
        [1x] https://calteches.library.caltech.edu/648/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/648/2/Contents.html
        [1x] https://calteches.library.caltech.edu/649/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/649/2/Contents.html
        [1x] https://calteches.library.caltech.edu/649/2/Letters.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/649/2/Contents.html
        [1x] https://calteches.library.caltech.edu/650/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/650/2/Contents.html
        [1x] https://calteches.library.caltech.edu/651/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/651/2/Contents.html
        [1x] https://calteches.library.caltech.edu/641/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/641/2/Contents.html
        [1x] https://calteches.library.caltech.edu/642/2/Issue.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/642/2/Contents.html
        [1x] https://calteches.library.caltech.edu/74/1/alumniseminar.pdf
             Found on 1 page(s):
                   - https://calteches.library.caltech.edu/74/1/Contents.html
- [ ] issue #150 Load usage stats from matomo
      using https://github.com/galter-dmt/invenio-analytics-importer
- [ ] issue #152 Description field deletion doesn't work
      It always deleted the last item. Fixed in Zenodo, so should be able to find fix and backport.
- [ ] issue #153 Reload licenses and make sure the old cc-pdm license is removed
      Hasn't been used on records (https://authors.library.caltech.edu/search?q=metadata.rights.id%3A%22cc-pdm%22&l=list&p=1&s=10&sort=bestmatch), but probably need to remove cc-pdm from the database manually
- [ ] issue #155 Put author editors into the csl file correctly
      They should be listed as editors so they show up in the citation correctly.
- [ ] issue #156 File addition with default preview doesn't work
      Need to report to RDM
- [ ] issue #157 Add DOI for alternate identifiers into the version panel
      Like happens in the citation.
- [ ] issue #158 Migrate CaltechCONF
      We'll need to have a separate redirection service, because the record ids collide. Add a subject to all records with "CaltechCONF".
- [ ] issue #160 Update license display
      Add abbreviations to the license title (CC-BY, CC-BY-NC) like Creative Commons Attribution (CC-BY) 4.0 International
      Remove descriptions.
- [ ] issue #163 authors v14.1 upgrade
      Investigate replacing uwsgi with gunicorn. A running example is https://github.com/front-matter/invenio-rdm-starter 
- [ ] issue #165 Submitting to a non-CaltechAUTHORS community isn't working
      The override we're doing to make CaltechAUTHORS the default seems to be too strict.
- [ ] issue #166 Community carousel updates
      The carousel should end on CaltechAUTHORS, not the last featured community.
- [ ] issue #168 Set logging for source IP addresses
      I've reconfigured InvenioRDM to accept the proxied IP address https://github.com/inveniosoftware/cookiecutter-invenio-rdm/pull/323/changes, but our logging via nginx and rdm still show cloudflare IP addresses. We should double check the configuratio nand figure out how to get the real source IP address into our logging https://developers.cloudflare.com/fundamentals/reference/http-headers/#x-forwarded-for
- [ ] issue #169 Deposit Form Defaults
      Set default publication status to Published. 
      Talk with Kathy about default for publisher
- [ ] issue #170 Set up collections
      For technical report series name and year
- [ ] issue #171 Migrate California Tech from Eprints
      Look at existing records in RDM and make an automated mapping from Eprints.
- [ ] issue #172 Turn on version reviews
      https://inveniordm.docs.cern.ch/operate/customize/requests/#require-reviews-for-each-record-version
- [ ] issue #173 Turn on publication year facet
      https://inveniordm.docs.cern.ch/operate/customize/search/#configure-date-range-facets
- [ ] issue #176 Update licenses
      Licenses like

      ```
      rights	{
      "title" {"en":	"Other"}
      "description":	{"en":"No commercial reproduction, distribution, display or performance rights in this work are provided."}}
      ```

      Should be replaced with:

      ```
      "id":"default"
      ```
- [ ] issue #179 Investigate stale records in the queue
      https://authors.library.caltech.edu/communities/caltechauthors/requests/0d2e131f-3bbe-4c8c-b468-de75e5472b2f and https://authors.library.caltech.edu/communities/caltechauthors/requests/54d27776-2cf0-4144-836a-943f2d215685 show up in the InvenioRDM community requests list https://authors.library.caltech.edu/communities/aedd135f-227e-4fdf-9476-5b3fd011bac6/requests?q=&f=is_open%3Atrue&l=list&p=1&s=10&sort=newest, but the requests have been accepted so they shouldn't show up there anymore. I have tried to do a full reindex and that hasn't helped. So there must be something stale in the database or indexing that is causing the problem.
- [ ] issue #180 Harvest from arxiv and published papers
      From https://sites.google.com/view/bbringmann/publications direct into authors.
- [ ] issue #181 FIx documentation for run book to setup CaltechAUTHORS
      For the run blank startup instructions has a missing step of downloading vocabularies from cold which could probably be automated.

      Also I need to figure out where to include thises in the caltechlibrary/caltechauthors repository so they are always available.
- [ ] issue #183 Make title field expandable
      Long titles are a pain to edit because the box in the deposit form is one line. This is probably a fix that can be sent back to RDM. 
- [ ] issue #192 Names vocabulary: every legacy record carries stray top-level id and pid keys that block updates (confirmed on test and production)
          ## Summary

      Every legacy record in the `names` vocabulary carries two stray top-level keys, `id` and `pid`, in its stored JSON. The names JSON schema sets `additionalProperties: false` and allows neither, so **updating such a record through the names service fails** until the keys are removed. New records created through the service do not have them.

      This was first seen on the test instance (authors.caltechlibrary.dev), and **a read-only check of production on 2026-11-09 shows the same condition there**: see below.

      This is a one-time data repair. It is filed separately from the COLD people sync (caltechlibrary/cold#122), which only *reports* these records and never repairs them, so until the repair is done that sync cannot update any existing names entry in production.

          ## What was observed

          **Production** (read-only counts, RDM v13, 2026-11-09):

          - `name_metadata` has 8,825 rows. **All 8,825 carry both `id` and `pid`** as top-level keys.
          - All 8,825 rows were created on 2023-08-18, the same day.
          - No other stray key is present.
          - `name_metadata_version` does not exist.

          **Test instance** (`invenio-vocabularies` 9.0.1), where the failure was reproduced:

          - It held the same 8,825 legacy rows before testing, so it appears to have been restored from production data.
          - The names schema allows only these top-level keys: `$schema`, `tags`, `scheme`, `name`, `given_name`, `family_name`, `identifiers`, `props`, `affiliations`.
          - `RecordService.update` merges the incoming data **into** the stored record, so the stored stray keys survive into the validated record. The failure shows as `Additional properties are not allowed ('pid' was unexpected)`, then `'id'` once `pid` is gone.
          - `invenio vocabularies update -v names` fails on the first such record for the same reason.
          - A record created through the service has neither key, and updates cleanly.
          - 593 records were repaired during testing and updated with no errors. 8,232 still carry the keys.

          ## Suspected cause (not verified)

      The 2023 migration into RDM. Every row being created on one day fits a single bulk load, but nothing has been traced.

          ## What a repair needs to do

      For each names record, drop any top-level key outside the allowed set, commit the record, and reindex. Nothing else about the record changes. On the test instance this was done in-process through the names service (resolve the record, delete the keys, commit) for 593 records with no errors.

          ## Cautions

          - **There is no revision history to fall back on.** `name_metadata_version` does not exist on production or the test instance, so a repair that goes wrong cannot be rolled back from the database. Take a SQL dump first.
          - Do a dry run that reports counts (records examined, records with stray keys, which keys) before writing anything.
          - Run it on the test instance before production, and reindex afterwards.

          ## Acceptance

          - A dry run reports how many records carry stray keys, and which keys.
          - After the repair, no `name_metadata` row has a top-level key outside the schema's allowed set, and the names search index agrees.
          - Updating a previously affected record through the names service succeeds.
          - The repair is idempotent: a second run changes nothing.
