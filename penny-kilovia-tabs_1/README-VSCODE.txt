PENNY KILOVOO VIEW POINT — VS CODE PROJECT

1. Extract this ZIP file.
2. In VS Code choose File > Open Folder and select the extracted penny-kilovoo-vscode folder.
3. Keep index.html and the assets folder together. Do not move index.html out of this folder.
4. Install the Live Server extension (if needed), right-click index.html, and choose Open with Live Server.

The image paths in index.html are relative paths such as assets/pool-sunset.webp.
All supplied hotel photos are included in assets/.


Latest navigation update: full-screen hero, removed the lower location/explore strip, moved Enquire into the dark top navigation, added Restaurant, and replaced the right-side heart/enquire controls with Admin. The Admin link currently directs to the contact section; connect it to a real authenticated admin dashboard before production use.


Tab layout update: the page is now full screen with no frame. Home, Experience, Restaurant and Enquire switch instantly (no scrolling to sections). Only Experience scrolls. Restaurant is intentionally empty - add its content inside <section id="view-restaurant"> in index.html. Stay and Gallery were removed.
