This is an initial draft of a checklist for releasing CIRM.

## Overall procedure

We won't repeat all of the standard procedures that should be followed by any of our deployments. This just summarizes within the context of CIRM.

1. Our CI server (`cirm-dev`) should be tracking the latest master branches of code for all relevant repos.
2. We should check the CI server to see that all of the features are working correctly.
  - if tests fail, we should report them to the appropriate developer(s), file issues, track until completed, and repeat from step 1.
3. We then tag the repos.
4. Re-deploy, VM-rebuild, of the staging server (`cirm-staging`)
5. Test the staging server to confirm that all of the tagged, deployed code works correctly for the CIRM use case.
  - if tests fail, report to developer(s), file issues, track until completed, and repeat from step 1.
6. Schedule a deployment window with the users (in this case, check with Seth and Rianna at BCC)
7. Then deploy to the production server (`cirm.isrd.isi.edu`)
8. Post-release test to make sure the updated site is working correctly.
  - Follow the shortlist of tests again to confirm.

## Shortlist of tests

Each upstream repo should have its own automated tests and we can begin by checking the Travis-CI generated 'badges' on the repos that reports whether the tests are passing. For an individual use case, we still need to do some tests which can check for software and non-software (database, annotation, configuration, etc.) sources of bugs.

Things to check for:

- [ ] Is the home page correct (either a static page for the use case, or a redirect into Chaise search of the **Scan** table)?
- [ ] Is login / logout working correctly?
- [ ] Are the navbar menus correct? and are the working correctly?
  - Do the links take you to the correct app via its permalink?
  - Does the app correctly refresh itself when only the fragment identifier changes?
  - If the use case has a navbar on static pages is it consistent with the configured navbar on the Chaise apps?
    - The following menus and submenus will be present:
      - `Dashboard`
        - `Scans by Date`
        - `Scans by Species`
        - `Scans by Probe`
        - `Scans by Gene`
      - `Search`
        - `Experiment`
        - `Scan`
        - `Slide`
        - `Specimen`
        - `Collection`
      - `Create`
        - `Experiment`
        - `Slide`
        - `Specimen`
        - `Collection`
      - `Vocabulary`
        - `Experiment Type`
        - `Gene`
        - `Probe`
        - `Species`
        - `Tissue`
      - `Admin`
        - `Box Label Printer`
          - `Check Connection`
          - `Get Status`
        - `Slide Label Printer`
          - `Check Connection`
          - `Get Status`
      - `Users`
  - Does the home page link (found in the upper left of the page) return you to the correct page?
- [ ] Are each of the entry links (from the navbar, from the home page, etc.) working correctly and the respective app loads and functions correctly?
- [ ] Is the correct list of "Attributes" found in the Facet control for each searchable table?
  - The following attributes will be preselected:
    - `Experiment`
      - `Submitted By`
      - `Probe`
      - `Experiment Type`
    - `Scan`
      - `Submitted By`
      - `Species`
      - `Age`
      - `Gene`
      - `Probe`
      - `Experiment Type`
    - `Slide`
      - `Seq.`
      - `Number of Scans`
    - `Specimen`
      - `Submitted By`
      - `Species`
      - `Age`
      - `Gene`
      - `Tissue`
- [ ] Is the text search on the facets control working correctly (i.e., the reverse index has been properly setup and updated)? This should be tested for each searchable table (e.g., Specimen, Experiment, Slide, Scan).
- [ ] Are the printer controls working? This can be difficult to fully test until production but some limited, basic test should be performed if possible.
- [ ] Are any links (within records) that involve special characters (e.g., "...H&E...") broken?
- [ ] Are the edit permissions set correctly?
  - Create a Specimen
    - Add Genes
    - Delete Genes
  - Create an Experiment
    - Add Probes
    - Remove Probes
    - Add Slide
    - Remove Slide
  - Delete Specimen 
  - Delete Experiment
- [ ] Is the image viewer working correctly?
  - We have one image loaded on dev and staging that allows testing.
  - Is the image correctly visible?
  - Do the controls (zoom in/out, reset) working correctly? This must be tested from the blue button controls not just within the OSD iframe.
  - Does the screen shot feature work?
  - Can you add/remove an image annotation?
  - Can you search within the image annotations?
- [ ] Are the Dashboard plots rendering correctly?