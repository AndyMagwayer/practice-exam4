# practice-exam4

## Inspect the overlapping portrait and caption row

The `.ben` row in [practice-startkit/styles/main.css](practice-startkit/styles/main.css) uses `inline-flex`, a `15%` left margin, and `margin-right: -120px` on an 80px-wide image. A negative margin greater than the image width can pull the following caption over the artwork. Test the name and portrait at different zoom levels; replace the negative spacing with a deliberate flex gap if the two should sit side by side.
