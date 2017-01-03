### Adding Seeds From Live Web
![Add Seed Live Web](images/addSeed.png)

Adding a seed from the live web is a simple as entering in the url of the seed, selecting an archive configuring and pressing the `Add and Archive Now` button.

##### Archive Configuration
The archive configuration determines how the page, it's embedded resources and links from the page will be preserved.

<dl>
  <dt>Page Only</dt>
  <dd>Preserve the page such that there is no difference when replaying the page from viewing the page in a web browser at preservation time</dd>
  <dt>Page + Same Domain Links</dt>
  <dd>Page Only option plus retrieve all links found on the page that come from the same domain as the page</dd>
  <dt>Page + All internal and external links</dt>
  <dd>Page + Same Domain Link option plus all links from other domains</dd>
</dl>

##### Check Seed
The `Check Seed` button allows you view summary information about the seed url.

This summary information includes the *HTTP Status Code* and information about the embedded resources contained in the page.

An example of this functionality can be seen below for `http://example.com`

![Check Seed](images/checkSeed.png)


### Adding Seeds From (W)arc files from the filesystem
Seeds can also be added from the file system of the host machine by clicking the `From Filesystem` button located at the upper right-hand corner of the *Add Seed* screen. The interface for this is seen below.

![Add Seed From Filesystem](images/addSeedFs.png)

To add a (W)arc file simply drag and drop it into the screen. Once WAIL has processed the (W)arc file the selection process for the seed's url will be displayed as seen below.

![Choosing Correct Seed From Filesystem Add](images/chooseCorrectSeedFsAdd.png)

Once the seed's url has been selected clicking on the `Add (W)arc Seed(s)` button will add the file to the collection and it will be available for replay from the [[view collection screen|Collections]].
