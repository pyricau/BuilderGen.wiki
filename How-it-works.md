This page describes how BuilderGen works internally.

Now that you know how to [configure](Configure) and [use](Usage) BuilderGen, let's dig into the crude details.

## Entry point
BuilderGen uses [APT](http://download.oracle.com/javase/6/docs/technotes/guides/apt/index.html) to detect ```@Buildable``` annotations and generate source code at compile time. The code generation is done using [CodeModel](http://codemodel.java.net/), which provides a programmatic API to create Java code.

The [META-INF/services/javax.annotation.processing.Processor](https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/resources/META-INF/services/javax.annotation.processing.Processor) file defines which class should be used for processing annotations: [BuilderGenProcessor](https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/processing/BuilderGenProcessor.java).

The [BuilderGenProcessor](https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/processing/BuilderGenProcessor.java) processes ```@Buildable``` annotated classes in three main steps : validation, modelling, source code generation.

## Validating the annotations

The [BuildableValidator](https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/validation/BuildableValidator.java) validates each annotated class one at a time. If a ```@Buildable``` annotated class is not valid, a compilation error is added to the related element (e.g. ```processingEnv.getMessager().printMessage(Kind.ERROR, "an error !", element)```).


## Modelling the corresponding source code
The [ModelBuilder](https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/modeling/ModelBuilder.java) processes all validated annotated classes, one at a time. It works with a [JCodeModel](http://codemodel.java.net/nonav/apidocs/com/sun/codemodel/JCodeModel.html) and uses the [CodeModel](http://codemodel.java.net/) API to generate the needed code tree (e.g. ```new JCodeModel()._class("com.foo.bar.SomeClass")```.

## Generating the final source code

Last but not least, the [SourceGenerator](https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/generation/SourceGenerator.java) generates the sources code using [CodeModel](http://codemodel.java.net/). The code location is provided by [APT](http://download.oracle.com/javase/6/docs/technotes/guides/apt/index.html).

