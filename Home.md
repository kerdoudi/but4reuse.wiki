<!DOCTYPE html>
<html>

<head>
  
</head>

<body>

  <h2 id="title" style="text-align: center;">A Hybrid Approach for Software Architecture Product Lines Engineering</h2>
  
   <p style="text-align: center;"> Mohamed Lamine Kerdoudi, Tewik Ziadi, Chouki Tibermacine, Salah Sadou</p>
   
   
   
  <p>In this web page, we present the implementation details of our approach.</p>

  <h3>Contents </h3>
  <ul>
    <li> <a href='#Abstract'>Abstract</a></li>
    <li> <a href='#Overview'>1. Overview</a></li>
    <li> <a href='#EclipseSoftware'>2. Eclipse-Software Architectures Adapter </a></li>
    <li> <a href='#Multi-views'>3. Multi-views SAPL construction for Eclipse Software Architecture Variants</a></li>
    <li> <a href='#recsapl'>4. Graphical visualization of the Recovered SAPL </a></li>
    <li> <a href='#revvar'>5. Reverse Engineering of the Eclipse Variants </a></li>
    <li> <a href='#6sec'>6. FeatureIDE Software Architecture Composer</a></li>
  </ul>

  <h3 id="Abstract">Abstract</h3>

  <p>A large software system exists in different forms, as different variants targeting different business needs and users. This kind of systems is provided as a set of "independent" software products and not as a "single whole". Developers use ad-hoc mechanisms to manage variability.  We defend a vision of software development where we consider an SPL architecture starting from which the architecture of each software variant can be derived before its implementation. Indeed,  each derived software variant can have its own life.  In this paper, we propose a novel approach for Software Architecture Product Line Engineering. It consists of two processes, first a generic process for recovering an architecture model which is a product line of "software architectures" from large-sized software variants. Using the recovered Software Architecture Product Line (SAPL), we propose, as a second process, a forward engineering process to derive new customized software architecture variants. The approach is experimented on 13 Eclipse IDE variants and a benchmark also based on Eclipse IDE. Our results showed that we can accurately reconstruct such an SAPL and derive effectively pertinent variants. Our study provides insights that recovering SAPL and then deriving software architectures before their implementations offers good documentation to understand the software before changing it. </p>

  <h2 id="Overview">1. Overview</h2>
  <p>We use the OSGi Java framework and the software architecture of applications like the IDE Eclipse for illustrating
    our proposals. The OSGi specification defines a component model and a framework for creating highly modular Java
    systems. Eclipse-based applications run on top of Equinox which is the reference implementation of the OSGi
    specification. These applications are a collection of similar software products that share a set of software assets.
    Eclipse offers a set of "products" (following Eclipse terminology they are called "packages") where each one is a
    large-sized Java application composed of hundreds to thousands of components, registering and consuming hundreds of
    services. This complex structure requires a considerable effort to understand all dependencies when building a new
    product. </p>

  <p>Currently, if a developer wants to create a customized Eclipse-based IDE, she/he has to select one of the default products (available here: https://www.eclipse.org/downloads/packages/release) (for instance, IDE for C/C++ Developers) and then manually install new features which meet her/his requirements, before adding new functionality to the IDE. 
Besides, for a given set of Eclipse IDE variants, it is not easy to see the variability points among them. Developers often use ad-hoc mechanisms to manage variability and they do not benefit from the SPLE framework. It is difficult to create a new customized Eclipse IDE variant that only contains a set of desired features (not all the predefined features of an existing product). In fact, the developers should manually analyze and understand the components of the Eclipse IDE variants to identify the common features and then adding the desired features. This task is a cumbersome and error-prone activity for a developer, especially that in most cases Eclipse IDEs are too large and complex.  
In addition, the different Eclipse IDE variants that can be derived from the same SPL must be able to evolve independently and without constraints. </p>

  <h2 id="EclipseSoftware">2. Eclipse-Software Architectures Adapter </h2>

  <p>But4Reuse relies on adapters to support different artifact types. We present here our <a href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.adapters.softarchitectures">adapter for Eclipse-Software Architectures </a>.
    First, we recover the software architecture of each Eclipse input variant.
    The adapter uses the recovered software architectures to perform mainly the following
    activities : </p>

  <ul>
    <li>decomposes the variants,</li>
    <li>identify the elements, </li>
    <li>apply a similarity strategy between elements </li>
    <li>identify structural dependencies </li>
    <li>identify blocks and name features</li>
  </ul>

  <h3 style="color: chocolate;"> <span>&#10146;</span> Input Variants</h3>
  <p>The following figure shows the set of Eclipse-based applications that are used as input variants. We have
    selected an official Eclipse release (Eclipse 2020-03 R) that contains 13 variants which are downloaded from: <a
      href="https://www.eclipse.org/downloads/packages/release/2020-03/r">https://www.eclipse.org/downloads/packages/release/2020-03/r</a>
  </p>

  <img class="myImages" id="myImg" src="img/1_inputvars.png" alt="inputvars" style="width:100%;max-width:500px">


  <h3 style="color: chocolate;"> <span>&#10146;</span>Selection of Software Architecture Adapter </h3>
  <p>The following figure shows how our Software Architecture Adapter has been selected: </p>

  <img class="myImages" id="myImg" src="img/2_adapter_selection.png" alt="adapter_selection"
    style="width:100%;max-width:500px">


  <h3 style="color: chocolate;"> <span>&#10146;</span>Results of Adaptation </h3>

  <p>We present in the following figure the result of Adaptation.: a set of blocks that are named automatically  </p>
<p> All features have been assigned automatically to blocks, thanks to the word cloud that
is used to name the identified blocks starting from words that are
extracted from the elements names (extension, service, interface, etc.).</p>
  <p>The common part between all the variants represents the "Block 0" that is named "Eclipse core equinox". This
    represents the core components that must exist in each variant</p>
  <img class="myImages" id="myImg" src="img/3_identifiedfeatures.png" alt="adapter_selection"
    style="width:100%;max-width:400px">


  <h2 id="Multi-views">3. Multi-views SAPL construction for Eclipse Software Architecture Variants</h2>
  <p>In order to construct the <b>OSGi SAPL</b>, the developer can use our tool, which is implemented as separate
    plug-in (named <b>" <a
      href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.archmodel.synthesis"> org.but4reuse.archmodel.synthesis </a></b>). In the current implementation the feature software
    architecture is related to OSGi Component Based systems. This plug-in provides an extension-point for other
    developers to contribute by developing extensions for generating for other kinds of component-based software product
    lines, such as applications built with Java 9+ module system. These developers need only to declare the extension
    and to implement a predefined interface (named "ISoftwareArchitectureProductLineSynthesis") provided by our plug-in.
  </p>
  <p>The following figure shows how to perform the action of creating SAPL </p>

  <img class="myImages" id="myImg" src="img/4_sapl.png" alt="adapter_selection" style="width:100%;max-width:500px">

  <p>Several techniques have been proposed in the literature which aim to synthesize the feature model. We have reused
    the techniques that are integrated in the But4Reuse. In the first technique, we the SAPL has a flat organization
    (all the features have the same level). The second technique is "the alternative before hierarchy model". It is
    based on calculating first the alternative constructions from the identified mutual exclusion constraints between
    features, and then create a hierarchy using the requires constraints (in the previous figure the two SAPL are
    created). The developer can select one or several techniques from preference page.</p>


  <h2 id="recsapl">4. Graphical Visualization of the Recovered SAPL </h2>

  <p>Our plug-in provides an editor that allows to visualize graphically the SAPL. 
This editor is implemented using the following plugins:

<ul>
    <li><b> <a
      href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.archmodel.synthesis.diagram"> org.but4reuse.archmodel.synthesis.diagram </a></b></li>
    <li><b> <a
      href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.archmodel.synthesis.edit"> org.but4reuse.archmodel.synthesis.edit </a></b> </li>
    <li><b> <a
      href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.archmodel.synthesis.editor"> org.but4reuse.archmodel.synthesis.editor </a></b> </li>
    <li><b> <a
      href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.archmodel.synthesis.tests"> org.but4reuse.archmodel.synthesis.tests </a></b> </li>
    <li><b> <a
      href="https://github.com/kerdoudi/but4reuse/tree/master/plugins/org.but4reuse.archmodel.synthesis.subdiagram"> org.but4reuse.archmodel.synthesis.subdiagram </a></b></li>
  </ul>

First, the SAPL can be visualized as
    a compact representation of all the assets of the SAPL in terms of "features". The following figure depicts the
    reconstructed SAPL using the alternative before hierarchy technique. </p>

  <img class="myImages" id="myImg" src="img/5_visualize_sapl.png" alt="adapter_selection"
    style="width:600%;max-width:1400px" height="300">
  <p>Second, we enable the developer to click twice on a given feature in order to visualize its architecture, which can
    be opened in another editor. In this way, instead of visualizing the whole SAPL in one screen, we assist the
    developer to understand features progressively.</p>
  <p>The following figure shows an excerpt of the architecture of the feature "eclipse EMF Sirius". For instance, we can
    see in this model the component "Adapt History Model" provides an extension-point which is extended by several
    plugins.</p>

  <img class="myImages" id="myImg" src="img/6_emf_feature.png" alt="adapter_selection"
    style="width:100%;max-width:600px">

  <h2 id="revvar">5. Reverse Engineering of the Eclipse Variants </h2>

  <p> Our plug-in can perform the software architecture recovering for each
    Eclipse variant as standalone function (not during the adaptation). We can see this in the following figure.</p>

  <img class="myImages" id="myImg" src="img/7_re_eclipse_vars.png" alt="adapter_selection"
    style="width:100%;max-width:600px">

  <p>In the current implementation, the software architecture of each Eclipse variant is recovered using a algorithm
    where the output architecture is presented as a flat organization. Our plug-in provides an extension-point for other
    developers to contribute by developing extensions for recovering the software architecture variants using
    personalized algorithm such as FCA, WCA, etc. These developers need only to declare the extension and to implement a
    predefined interface (named "ISoftwareArchitectureVariantRecovery") provided by our plug-in. The following figure
    shows the preference page for selecting the SAR algorithm.</p>

  <img class="myImages" id="myImg" src="img/8_extend_re.png" alt="adapter_selection" style="width:100%;max-width:600px">

  <h2 id="6sec">6. FeatureIDE Software Architecture Composer </h2>
  <p>In order to derive a new Eclipse Software Architecture variant, the developer can use our FeatureIDE Software
    Architecture Composer. It is an extension of the point "de.ovgu.featureide.core.composers" that is provided by the
    FeatureIDE Framework (We used the <b>"de.ovgu.featureide" version 3.6.2.202001302143</b>). </p>

  <p>The derivation is performed by following these steps: </p>
  <ol>
    <li>Generate the feature model using the existing function in But4Reuse.</li>
    <li>Create a new Feature IDE Project by selecting our Software Architecture Composer as in the following figure</li>

    <img class="myImages" id="myImg" src="img/9_sa_composerselection.png" alt="adapter_selection"
      style="width:100%;max-width:600px">
      <br>
    <li>Copy the recovered SAPL and the generated feature model in the new created Project.</li>
    <li>Copy the assets (fragments of architectures) that are corresponding to the identified features into the
      "features" folder. </li>
    <li>Configure manually the SAPL by selecting a set of desired features among an identified list.</li>
    <li>After an automatic check of constraints and selecting automatically the features that are meeting constraints,
      our composer generates a new Software Architecture variant by composing the reusable assets.</li>

      <br>
    <img class="myImages" id="myImg" src="img/10_derive.png" alt="adapter_selection" style="width:100%;max-width:600px">
  </ol>

  <p>The new architecture model (generated in the "bin" folder)  represents the structure of the selected features and their relationships without variability information, which is useful for the understanding purpose. 
    At the end, the new variant is generated by collecting the extracted software assets which correspond to the selected features.
    </p>
  <div id="myModal" class="modal">
    <span class="close">&times;</span>
    <img class="modal-content" id="img01">
    <div id="caption"></div>
  </div>


  <script>
    // Get the modal
    // create references to the modal...
    var modal = document.getElementById('myModal');
    // to all images -- note I'm using a class!
    var images = document.getElementsByClassName('myImages');
    // the image in the modal
    var modalImg = document.getElementById("img01");
    // and the caption in the modal
    var captionText = document.getElementById("caption");

    // Go through all of the images with our custom class
    for (var i = 0; i < images.length; i++) {
      var img = images[i];
      // and attach our click listener for this image.
      img.onclick = function (evt) {
        modal.style.display = "block";
        modalImg.src = this.src;
        captionText.innerHTML = this.alt;
      }
    }

    var span = document.getElementsByClassName("close")[0];

    span.onclick = function () {
      modal.style.display = "none";
    }
  </script>


</body>

</html>
