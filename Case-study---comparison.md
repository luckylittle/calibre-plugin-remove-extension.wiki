The goal of this page is to compare retail eBook [Hands-On Machine Learning on Google Cloud Platform](https://www.packtpub.com/big-data-and-business-intelligence/machine-learning-google-cloud-platform) with the eBook from [O'Reilly Safari Books Online](http://my.safaribooksonline.com/book/programming/machine-learning/9781788393485) exported using [my method](https://github.com/luckylittle/calibre-plugin-remove-extension/wiki).

# Size

* Retail ebook: `23 185 398` (smaller)
* Safari ebook: `23 947 854` (bigger)

# MD5 Checksum

* Retail ebook: `fb8288fe79474c4a591e579a92f1beb0`
* Safari ebook: irrelevant

# The folder structure

* Retail ebook:
```
.
├── assets/
├── css/
└── META-INF/
```
* Safari ebook:
```
.
├── 9781788393485
├── css
├── images
│   └── 9781788393485
│       └── assets
│           └── assets
└── META-INF
```

# The amount of files
* Retail ebook:
```
.                            <-- *.xhtml (310), book.opf, mimetype, toc.ncx
├── assets/                  <-- *.png (366), *.jpg (3)
├── css/                     <-- style.css
└── META-INF/                <-- com.apple.ibooks.display-options.xml, container.xml
```
* Safari ebook:
```
.                            <-- metadata.opf, mimetype, toc.ncx
├── 9781788393485            <-- *_xhtml (310)
├── css                      <-- style.css
├── images
│   └── 9781788393485
│       └── assets
│           └── assets       <-- *.png (364), *.jpg (3)
└── META-INF                 <-- container.xml
```

# Comparison of images

Safari images have watermarks, but the filenames are the same. Retail ebook has 2 more pictures than Safari eBook:

`0cdcd1f5-7414-42c6-a423-d76aa0154530.png`: ![0cdcd1f5-7414-42c6-a423-d76aa0154530.png](https://i.imgur.com/V814neR.png)

`4f8a4031-ac43-4b35-8f26-cc11cdaa9757.png`: ![4f8a4031-ac43-4b35-8f26-cc11cdaa9757.png](https://i.imgur.com/vd0hxpr.png)

_Note: Both images are linked in `book.opf` and `css/style.css`_

# Comparison of HTML pages

Both eBooks have 310 pages and they have exactly the same names.

* Cover page (``):

```diff
1,14c1,4
< <?xml version="1.0" encoding="utf-8" standalone="no"?>
< <html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops" xml:lang="en" lang="en">
<     <head>
<         <title>Hands-On Machine Learning on Google Cloud Platform</title>
<         <meta charset="utf-8"/>
<         <link rel="stylesheet" href="css/style.css" type="text/css" />
<         <meta name="EPB-UUID" content="978-1-78839-887-9" />
<     </head>
<     <body>
<         <figure id="cover-image">
<             <img class="cover-image" src="assets/ebf1b74c-35fc-43c1-967d-f1f0d15bb9c6.png" alt="Hands-On Machine Learning on Google Cloud Platform" />
<         </figure>
<     </body>
< </html>
---
> <?xml version='1.0' encoding='utf-8'?>
> <html xmlns="http://www.w3.org/1999/xhtml"><head/><body><content id="9781788393485/cover_xhtml" format="xhtml" nodetypeset="all" previewonerror="true"><figure id="cover-image">
>             <img src="../images/9781788393485/assets/assets/ebf1b74c-35fc-43c1-967d-f1f0d15bb9c6.png" class="epub__cover-image" alt="Hands-On Machine Learning on Google Cloud Platform"/>
>         </figure></content></body></html>
\ No newline at end of file
```

* First page (`ebd643a8-3d53-4f07-a4a7-d592d250026e`):

```diff
1,11c1,2
< <?xml version="1.0" encoding="UTF-8" standalone="no"?>
< <!DOCTYPE html>
< <html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops">
<     <head>
<         <title>Title Page</title>
<         <link rel="stylesheet" href="css/style.css" type="text/css"/>
<         <meta charset="utf-8"/>
<     </head>
< 
<     <body>
<         <section>
---
> <?xml version='1.0' encoding='utf-8'?>
> <html xmlns="http://www.w3.org/1999/xhtml"><head/><body><content id="9781788393485/ebd643a8_3d53_4f07_a4a7_d592d250026e_xhtml" format="xhtml" nodetypeset="all" previewonerror="true"><section>
16,20c7,11
< <div class="title-page-name"><strong>Hands-On Machine Learning on Google Cloud Platform<br />
< <br />
< <br /></strong>
< <p>&#160;</p>
< <p>&#160;</p>
---
> <div class="epub__title-page-name"><strong><a name="Machine Learning"></a>Hands-On Machine Learning on Google Cloud Platform<br/>
> <br/>
> <br/></strong>
> <p> </p>
> <p> </p>
22,48c13,39
< <div class="title-page-tagline">Implementing smart and efficient analytics using Cloud ML Engine</div>
< <p class="mce-root"></p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <div class="title-page-author-name"><span>Giuseppe Ciaburro</span></div>
< <div class="title-page-author-name"><span>V Kishore Ayyadevara</span></div>
< <div class="title-page-author-name"><span>Alexis Perrier</span></div>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p>&#160;</p>
< <p class="mce-root"></p>
< <p class="mce-root"><img class="alignnone size-full wp-image-110 image-border" src="assets/61c0e301-8028-4d91-ab0b-cdb8b5cd70b5.png" style="width:11.83em;height:4.00em;" /></p>
< <div class="CDPAlignLeft CDPAlign"><strong><strong>BIRMINGHAM - MUMBAI</strong></strong></div>
< <p class="mce-root"></p>
---
> <div class="epub__title-page-tagline"><a name="analytics using"></a>Implementing smart and efficient analytics using Cloud ML Engine</div>
> <p class="epub__mce-root"></p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <div class="epub__title-page-author-name"><span>Giuseppe Ciaburro</span></div>
> <div class="epub__title-page-author-name"><span>V Kishore Ayyadevara</span></div>
> <div class="epub__title-page-author-name"><span>Alexis Perrier</span></div>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p> </p>
> <p class="epub__mce-root"></p>
> <p class="epub__mce-root"><img src="../images/9781788393485/assets/assets/61c0e301-8028-4d91-ab0b-cdb8b5cd70b5.png" class="epub__alignnone epub__size-full epub__wp-image-110 epub__image-border" style="width:11.83em;height:4.00em;"/></p>
> <div class="epub__CDPAlignLeft epub__CDPAlign"><strong><strong>BIRMINGHAM - MUMBAI</strong></strong></div>
> <p class="epub__mce-root"></p>
54,57c45
<         </section>
<     </body>
< 
< </html>
---
>         </section></content></body></html>
\ No newline at end of file
```

* Random page `0034f596-c459-4f99-a08c-aa1b3e3c989b`:

```diff
1,11c1,2
< <?xml version="1.0" encoding="UTF-8" standalone="no"?>
< <!DOCTYPE html>
< <html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops">
<     <head>
<         <title>Roles and permissions</title>
<         <link rel="stylesheet" href="css/style.css" type="text/css"/>
<         <meta charset="utf-8"/>
<     </head>
< 
<     <body>
<         <section>
---
> <?xml version='1.0' encoding='utf-8'?>
> <html xmlns="http://www.w3.org/1999/xhtml"><head/><body><content id="9781788393485/0034f596_c459_4f99_a08c_aa1b3e3c989b_xhtml" format="xhtml" nodetypeset="all" previewonerror="true"><section>
14c5
<                     <h1 class='header-title'>Roles and permissions</h1>
---
>                     <h1 class="epub__header-title"><a name="Roles and"></a>Roles and permissions</h1>
19c10
< <p>By default, when you create a new project, your Google account is set as the owner of the project with full permissions and access across all the project's resources and billing. In the roles section of the IAM page, <a href="https://console.cloud.google.com/iam-admin/roles/">https://console.cloud.google.com/iam-admin/roles/</a>, you can add people to your project and define the role for that person. You can also create new custom roles on a service-by-service basis or allocate predefined roles organized by the services.</p>
---
> <p><a name="a new"></a>By default, when you create a new project, your Google account is set as the owner of the project with full permissions and access across all the project's resources and billing. In the roles section of the IAM page, <a href="https://console.cloud.google.com/iam-admin/roles/" target="_new">https://console.cloud.google.com/iam-admin/roles/</a><a name="role for"></a>, you can add people to your project and define the role for that person. You can also create new custom roles on a service-by-service basis or allocate predefined roles organized by the services.</p>
21c12
< <li>Go to the IAM page and select the project you just created, if it's not already selected: <a href="https://console.cloud.google.com/iam-admin/iam/project">https://console.cloud.google.com/iam-admin/iam/project</a>. You should see your Google account email as the owner of the project.</li>
---
> <li><a name="to the"></a>Go to the IAM page and select the project you just created, if it's not already selected: <a href="https://console.cloud.google.com/iam-admin/iam/project" target="_new">https://console.cloud.google.com/iam-admin/iam/project</a><a name="the owner"></a>. You should see your Google account email as the owner of the project.</li>
24,26c15,17
< <li>Click on <span class="packt_screen">+ ADD</span>.</li>
< <li>Input the person's Google account email (it has to correspond to an active Google account).</li>
< <li>Select all the roles for that person, as shown in the following screenshot:</li>
---
> <li>Click on <span class="epub__packt_screen">+ ADD</span>.</li>
> <li><a name="correspond to"></a>Input the person's Google account email (it has to correspond to an active Google account).</li>
> <li><a name="as shown"></a>Select all the roles for that person, as shown in the following screenshot:</li>
30,31c21,22
< <div class="CDPAlignCenter CDPAlign"><img src="assets/f0ae6b01-d93d-489c-9f76-f5058ce32cc2.png" style="width:43.00em;height:27.17em;" /></div>
< <p>The role menu is organized by services and administrative domain (billing, logging, and monitoring), and for each service, by level of access. Although this differs depending on the service, you can <span>roughly&#160;</span>choose between four types of roles:</p>
---
> <div class="epub__CDPAlignCenter epub__CDPAlign"><img src="../images/9781788393485/assets/assets/f0ae6b01-d93d-489c-9f76-f5058ce32cc2.png" style="width:43.00em;height:27.17em;"/></div>
> <p><a name="role menu"></a>The role menu is organized by services and administrative domain (billing, logging, and monitoring), and for each service, by level of access. Although this differs depending on the service, you can <span>roughly </span><a name="between four"></a>choose between four types of roles:</p>
35c26
< <li><strong>Editor/creator</strong>: Full control except for user management, SSL certificates, and deleting instances</li>
---
> <li><strong>Editor/creator</strong><a name="and deleting"></a>: Full control except for user management, SSL certificates, and deleting instances</li>
38,40c29,31
< <p>You can also create new custom made roles from the roles IAM page at&#160;<a href="https://console.cloud.google.com/iam-admin/roles/project?project=packt-gcp">https://console.cloud.google.com/iam-admin/roles/project?project=packt-gcp</a>.</p>
< <p>As you allocate new resources to your project, the platform creates the adequate and required roles and permissions between the services. You can view and manage these access permissions and associated roles from the info panel on the right of the manage resource page or the IAM page for the given project. Google does a great job of generating the right access levels, which makes the platform-user's life easier.</p>
< <div class="packt_infobox"><span class="packt_screen">Our Google Cloud project</span><em><br /></em>For this book I created the <kbd>packt-gcp</kbd> project. Since the name was unique across all other GCP projects, the project ID is also <kbd>packt-gcp</kbd>. And all the resources are created in the <span class="packt_screen">us-central1</span> zone.</div>
---
> <p><a name="You can"></a>You can also create new custom made roles from the roles IAM page at <a href="https://console.cloud.google.com/iam-admin/roles/project?project=packt-gcp" target="_new">https://console.cloud.google.com/iam-admin/roles/project?project=packt-gcp</a>.</p>
> <p><a name="resources to"></a>As you allocate new resources to your project, the platform creates the adequate and required roles and permissions between the services. You can view and manage these access permissions and associated roles from the info panel on the right of the manage resource page or the IAM page for the given project. Google does a great job of generating the right access levels, which makes the platform-user's life easier.</p>
> <div class="epub__packt_infobox"><span class="epub__packt_screen">Our Google Cloud project</span><em><br/></em>For this book I created the <kbd>packt-gcp</kbd><a name="project ID"></a> project. Since the name was unique across all other GCP projects, the project ID is also <kbd>packt-gcp</kbd><a name="all the"></a>. And all the resources are created in the <span class="epub__packt_screen">us-central1</span> zone.</div>
46,49c37
<         </section>
<     </body>
< 
< </html>
---
>         </section></content></body></html>
\ No newline at end of file
```
