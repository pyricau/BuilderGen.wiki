This page describes how BuilderGen works internally.

BuilderGen uses APT to detect ```@Buildable``` annotations and generate source code at compile time. The code generation is done using CodeModel, which provides a programmatic API to create Java code.

https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/resources/META-INF/services/javax.annotation.processing.Processor

=> info.piwai.buildergen.processing.BuilderGenProcessor

https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/processing/BuilderGenProcessor.java

https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/validation/BuildableValidator.java

https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/modeling/ModelBuilder.java

https://github.com/pyricau/BuilderGen/blob/master/buildergen/src/main/java/info/piwai/buildergen/generation/SourceGenerator.java