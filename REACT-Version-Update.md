# REACT Version Update
 
## REACT version update to REACT 18.
1. Update react and react-dom to version 18
2. Removing dependency from below libraries.
   "google-maps-react": "^2.0.6",
   "react-bootstrap-table-next": "^4.0.3",
   "react-bootstrap-table2-paginator": "^2.1.2",
   "react-html-parser": "^2.0.2",
   "react-magnific-popup": "^1.0.1",
   "react-router-sitemap": "^1.2.0",
   "react-swipeable-views": "^0.14.0"
3. Update react-scripts library.
   Old library dependency results in error at run time.
4. Current protvista libraries won’t work with react 18 so will need to update those.
5. Updating d3 has dependency on protvista and super search functionality.

## REACT version update to REACT 17.
1. Update node to v18.12.1.
2. Update npm to v8.19.2.
3. Update react and react-dom to version 17
4. Update react-router-dom,
   Replace props.history.location.hash to use useLocation hook,
   Replace props.location.search to use useLocation hook.
   Replace props.history.push to useNavigate hook.
   Replace props.history.goBack() to useNavigate hook (navigate(-1)).
   Replace props.history.length to window.history.length.
   Replace Switch with Routes.
   Replace component in Route with element to render components.
5. Update react-scripts library.
   Need to use --openssl-legacy-provider in start.
   "start": "react-scripts --openssl-legacy-provider start"
   Need to use --openssl-legacy-provider in build.
   "build": "react-scripts --openssl-legacy-provider build"
6. Update react-bootstrap to the latest.
   Bootstrap changed class name mr-1 to me-1
   Bootstrap changed class name ml-1 to ms-1.
   Bootstrap changed class names from -left to -start and -right to -end.
   Default Behavior of, size of Container class is changed.
   Default Behavior of Row class is changed.
   Accordion functionality changed.
7. Update material ui libraries.
   Comma separated auto text input needs changes.
8. Update all other dependent libraries to latest version.
9. Update docker node version.
10. Update docker scripts to install old legacy libraries.
    RUN npm install google-maps-react@2.0.6 --silent --legacy-peer-deps
    RUN npm install react-bootstrap-table-next@4.0.3 --silent --legacy-peer-deps
    RUN npm install react-bootstrap-table2-paginator@2.1.2 --silent --legacy-peer-deps
    RUN npm install react-html-parser@2.0.2 --silent --legacy-peer-deps
    RUN npm install react-magnific-popup@1.0.1 --silent --legacy-peer-deps
    RUN npm install react-router-sitemap@1.2.0 --silent --legacy-peer-deps
    RUN npm install react-swipeable-views@0.14.0 --silent --legacy-peer-deps
11. Update docker nginx version.

## Scrolling issue when changing pages (REACT 17 migration issue)
Due to REACT 17 migration when user clicks on the links on pages user lands in the middle of pages and not on the top of page.

Related issue - Scrolling issue when changing pages
https://github.com/glygener/glygen-issues/issues/307

Fix implemented for details pages (in useEffect() hook),

/src/pages/GlycanDetail.js - line 201,
/src/pages/MotifDetail.js - line 152,
/src/pages/ProteinDetail.js - line 306,
/src/pages/PublicationDetail.js - line 113,
/src/pages/Siteview.js - line 298

```
    window.scrollTo({
      top: 0,
      behavior: "smooth",
    });

```
