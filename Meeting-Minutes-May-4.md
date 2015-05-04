## Meeting Minutes May 4

General Suggestions:
- don't focus too much on exceptions
- OCR service available if we need to extract text from images (if qr code yields no data at all)
- qr code uri is getting checked

Image Processing Suggestions:
- crop all images by 5px
- almost all insects are symmetric
- idea: try to ignore insect legs when specifying bounding boxes

Next:
- Optimize current results: preprocess image, de-noise background, consider aspect ratio
- resolve qr code uri and try to find it in some database
- surf / sift to extract prototypes