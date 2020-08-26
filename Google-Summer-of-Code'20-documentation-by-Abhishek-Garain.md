<p align="center">
<img src="https://abhi-blogs.web.app/images/gsoc_featured.svg" />
<img src="https://abhi-blogs.web.app/images/gsoc20/orgs.png" />
</p>

|     Name     	|                        [Abhishek Garain](https://github.com/abhi211199)                        	|
|:------------:	|:-------------------------------------------------------------:	|
| Organization 	| [Digital Impact Alliance (DIAL) at UN Foundation](https://www.digitalimpactalliance.org/) : [moja global](https://moja.global/) 	|
|    Project   	|               [Develop FLINT JSON User Interface](https://summerofcode.withgoogle.com/projects/#5965933887094784)               	|
| Mentors | [Guy Janssen](https://github.com/gmajan) and [Max Fellows](https://github.com/mfellows) |


## Introduction
The `FLINT JSON Editor` is a platform-independent desktop app built on [`Electron`](https://www.electronjs.org/), [`React`](https://reactjs.org/) and [`Webpack`](https://webpack.js.org/) and is mainly used to create projects from pre-defined packages/set of JSON files, to create a CFG file by choosing a set of JSON files, to open a project or set of JSON files either in a scratch based JSON editor or in a form based editor which will be used to power FLINT and its models.

## TL;DR
```
The document discusses about the features which were implemented during my coding period for GSoC'20. 
```
## [Demonstration Video](https://www.youtube.com/watch?v=0a3KSxyFuWg)
To easily explain the features and help you connect with the project, I have prepared a video demonstration explaining the features in a simplistic manner!

[![](https://img.youtube.com/vi/0a3KSxyFuWg/0.jpg)](https://www.youtube.com/watch?v=0a3KSxyFuWg "")

## Features and Pull Requests

A list of the Pull Requests made during the coding period can be found [here](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/issues?q=label%3Agsoc20+).

- **Create Project from predefined templates** : FLINT uses a specific set of JSON files for a particular type of project(`Standard GCBM Project`, `GCBM + Peatland Project` etc.) So to ease the effort of users, the users can now choose a specific type of project from the dashboard, choose a destination directory for the project, and the app creates a set of JSON files(templates), which can then be easily edited by users.

| ![](https://abhi-blogs.web.app/images/gsoc20/final1.png) | ![](https://abhi-blogs.web.app/images/gsoc20/final2.png) |
|:-----------------------------------------------------------------------------------------------------------:	|:---------------:	|

- **Create CFG File** : FLINT uses a .CFG file(config file) to point to the JSON files which are used for a particular project. To ease the efforts of users, a `transfer-list` is implemented, where users can choose the files for a project, and also choose to create only a CFG file or a CFG file along with the corresponding JSON files.

| <img src="https://abhi-blogs.web.app/images/gsoc20/final3.png" /> |<img src="https://abhi-blogs.web.app/images/gsoc20/final4.png" /> |
|:----------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------:|

- **Open Project** : The `Open Project` feature is used to open a project(which consists of multiple JSON files) at one go, thus users need not to select JSON files multiple times, thus reducing user efforts. Also, after seletion of the project, users will also have the flexibility to remove JSON files from the dashboard before launching editor. 

<p align="center">
<img src="https://abhi-blogs.web.app/images/gsoc20/final5.png" />
</p>

Also, a feature has been included, where user can simply open the project, after creating the project in the **Create Project** tab.

- **Open Files** : The `Open Files` feature is used to open multiple files selected by user, which may or may not belong to the same project. 

- **Editors**: The most ***coveted*** feature of the GSoC'20 project. This involves creating a **ScratchJSONEditor** and **Form-like Editors**.
    - **ScratchJSONEditor** : The **ScratchJSONEditor** is used to create/edit JSON files which does not align to the existing templates of FLINT's projects or can also be used to edit any JSON file in general. The editor uses [`jsoneditor`](https://www.npmjs.com/package/jsoneditor) API, and provides features like assigning a `value` as `array` or `string` etc. 

       ![](https://abhi-blogs.web.app/images/gsoc20/final6.png)
    
    - **Form-like Editors** : The **Form-like Editors** are used to create/edit JSON files which follows a particular pattern/syntax like `standard_gcbm_localdomain.json`, `peatland_pools.json` etc. The form provides all possible `keys` for a particular variant of JSON files(like `Libraries` or `LocalDomain` for `localdomain.json` variant files). The form like editor eases user efforts by providing all the `keys` and providing a proper UI(like `DatePicker/TimePicker`, options to `add/remove keys`, change `value`'s data-type etc), thus minimising chances of errors. Also, the editor provides a real-time JSON viewer tray, which helps to check the raw JSON tree as and when the JSON file is changed in the editor.

A demo of the form like editor can be found [here](https://gsoc-abhi-147d7.web.app/).


| <img src="https://abhi-blogs.web.app/images/gsoc20/final7.png" />  | <img src="https://abhi-blogs.web.app/images/gsoc20/final8.png" />  |
|---|---|
| <img src="https://abhi-blogs.web.app/images/gsoc20/final9.png" />  | <img src="https://abhi-blogs.web.app/images/gsoc20/final10.png" /> |


- **Tab Layout** : Inspired from the UI/UX of famous text-editors like VSCode or Atom, I have tried to integrate a tabbed based layout which helps to drag-and-drop a tab from one position to another. Also, for the ease of users, the directory of the currently opened file is shown at the title bar of the app.
<img src="https://abhi-blogs.web.app/images/gsoc20/final11.png" />
<img src="https://abhi-blogs.web.app/images/gsoc20/final12.png" />

- **File Operations** : File Operations like opening the files and saving the files are also implemented. Also, an accelerator for `Ctrl+S` is implemented, which helps to save the file right from the keyboard. Also, a save menu is placed in the app bar to save the file in focus.
<p align="center">
<img src="https://user-images.githubusercontent.com/36303692/89734670-27b18780-da7b-11ea-8878-cae20ff4b859.png" />
</p>
   
- **Other Features** : 
  - **Home Button** : The **Home** button helps users to navigate to the landing page from any particular location.(An accelerator for `Ctrl+Home` has also been registered for the functionality)

    <p align="center">
<img src="https://abhi-blogs.web.app/images/gsoc20/final13.png" />
</p>

## Issues 
- [#1](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/issues/1) was opened to discuss the workflow, designs and wireframes for the app.
- [#14](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/issues/14) was opened to discuss the overall layout of JSON files and to understand the intricate features of some `keys` in JSON files.

## Packaging of Apps
The app is built on Electron which explains that the app is meant to be platform independent. 
The v1 app can be found at [GitHub Releases](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/releases/tag/v1.0.0).

| [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Windows_logo_-_2012.svg/480px-Windows_logo_-_2012.svg.png" width=100 />](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/releases/download/v1.0.0/flint_json_editor-1.0.0.Setup.exe) | [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/ab/Logo-ubuntu_cof-orange-hex.svg/1024px-Logo-ubuntu_cof-orange-hex.svg.png" width=100 />](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/releases/download/v1.0.0/flint-json-editor_1.0.0_amd64.deb)  | [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Fedora_logo.svg/1024px-Fedora_logo.svg.png" width=100 />](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/releases/download/v1.0.0/flint_json_editor-1.0.0-1.x86_64.rpm)  | [<img src="https://upload.wikimedia.org/wikipedia/commons/7/71/Finder_icon_macOS_Yosemite.png" width=100 /> ](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/releases/download/v1.0.0/FLINT_JSON_Editor.dmg) | [<img src="https://cdn.pixabay.com/photo/2018/09/12/02/52/file-icon-3671167_960_720.png" width=100 />](https://github.com/moja-global/GSoC.FLINT.JSON_Interface/releases/download/v1.0.0/flint_json_editor-darwin-x64-1.0.0.zip) |
|---|---|---|---|---|


## Features to be Implemented
- Initially, during the pre GSoC period, I had pitched an idea of creating a dashboard which can control the execution of FLINT, check if necessary libraries(like pip libraries or vcpkg) are installed for smooth functioning of FLINT. But with the recent developments of the projects, various projects can be infused to create an universal dashboard, which can trigger FLINT(docker images or the core software), initiate my project to create JSON files, and visualise rasters simultaneously from a single platform.
- Also, I had pitched an idea of online storage facilities for JSON files, but as of now, the feature is not going to be included into the release, and will be shipped, once users of FLINT JSON Editor feels it to be an important one.
- Some of the templates involving `fintdata` configurations need to be implemented in a different way(maybe after a detailed testing and analysing user reviews).

## Weekly Blogs and Standups
- My weekly blogs can be found at [DIAL Hub](https://hub.osc.dial.community/t/moja-global-flint-json-user-interface/1578). Also, they can be found at my [personal blog](https://abhi-blogs.web.app).
- The weekly standups can be found at [DIAL Hub](https://hub.osc.dial.community) with heading *Weekly GSoC Standups for 2020-W[i]* (for eg: standup for [week35](https://hub.osc.dial.community/t/weekly-gsoc-standups-for-2020-w35/1857))

## Related Links
- The proposal which I used to apply for GSoC'20 can be found [here](https://docs.google.com/document/d/1XDxbOwVxCFk6oroJsGssB_MFXRYKdKhInRqidhtlw1w/edit?usp=sharing)!
- The schedule of deliverables can be found [here](https://docs.google.com/document/d/1dZtNWXXPdBDz9AmA5wtka65AybBUs5isruUsA_aRiOs/edit?usp=sharing).
- GSoC'20 day wise logs can be found [here](https://docs.google.com/document/d/1WWS5xFrP-TWe105JzuaVNyw-EsukD1AmRfgSnpNd9r8/edit?usp=sharing).
- My [LinkedIn](https://www.linkedin.com/in/abhi211199) profile!

## My Experience with moja global
So, it may be the most emotional part of the document. It has been almost six months working with the moja global community, particularly with @Guy and @Max, and I can firmly say that, the past six months has been a memorable and enchanting experience as a software developer. Had it been that I was not working with the project or moja global to be specific, I would have never mastered ElectronJS or wouldn't have thought of working with ReactJS, also working with an open source project made me a good programmer as it brings in an added responsibility to write quality code, so as future developers can scale up the project with great ease.

But as the saying goes by, *all good things (must) come to an end*, GSoC'20 has come to an end! But, to be optimistic, I am ready to extend my helping hand 👋 to the future developers who would like to scale up the project, also, I am ready to fix bugs(if users discovers any😀) in the project, so as to extend a smooth experience to our users.



## Thank You

[Guy Janssen](https://github.com/gmajan) and [Max Fellows](https://github.com/mfellows)

It was your constant support and guidance which led to the success of the project!

Signing off!

[Abhishek Garain](https://github.com/abhi211199)

*This article can also be found at [my personal blog](https://abhi-blogs.web.app/gsoc_docs/).*