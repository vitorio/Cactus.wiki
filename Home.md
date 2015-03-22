Notes on this Cactus fork:

Cloud object stores aren't file systems, which means you can have a slightly cleaner URL structure.  Instead of:

    www.example.com/                  }  /index.html

    www.example.com/about             }  301 Redirect to /about/ (or web browser "helpful" correction)

    www.example.com/about/            }  /about/index.html
    www.example.com/about/index.html  }  "

    www.example.com/about/asset.gif   }  /about/asset.gif

You can have:

    www.example.com/                  }  /index.html

    www.example.com/about             }  /about

    www.example.com/about/asset.gif   }  /about/asset.gif

    www.example.com/about/            }  403 Forbidden

As "about/" is technically a collection resource, this is slightly more correct.

Filesystems don't like this setup, though, because you have an `about` file that has no extension, and an `about` directory which has the same name as a file.  So, you need a static file generator that has a development server that can simulate this URL structure, but also upload things properly.

Apparently, you also need one that supports arbitrary names and locations of static asset folders, unlike Cactus, which only likes `/static`.