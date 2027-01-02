# A timeline of California's energy sources and uses, governing dominant social paradigms, and paradigm modifications from the Indigenous era to the present
A timeline that visualizes California’s historical development of energy sources and uses in relation to changing social paradigms (Figure ***). The tool utilizes Papa Parse to parse the underlying data from CSV files. The vis-timeline library visualizes the durations of individual entries and their associated historical events on a shared time scale. Users can switch between energy-sources and energy-uses views, zoom in and out across different periods, select timeline elements to explore related events, and export the chart as a JPEG image.

## Page structure

The chart sits in the page's `main` landmark, under a heading that screen readers announce but the page does not show.

## Libraries

`vendor/` holds unchanged copies of the libraries, so that the page does not depend on other sites or change when a library does:

- vis-timeline 8.8.5 (script and styles), which draws the chart
- html2canvas 1.4.1, which exports the image
- SheetJS (xlsx) 0.20.3, which reads the Google Sheets

To update a library, add the new file with its version in the name, change the address in `index.html`, and check both tabs and the image export.
