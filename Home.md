# Java Client for BioSIM Web API

by Mathieu Fortin, Jean-François Lavoie and Rémi Saint-Amant, Canadian Forest Service

## Introduction

The biosimclient library is a Java client that provides a connection to a Web API, which implements the [BioSIM](https://cfs.nrcan.gc.ca/projects/133) application developed by the Canadian Forest Service. This library is the back-end of an [R package](https://github.com/RNCan/BioSimClient_R/wiki), but it can be used independently.

## Reference

Fortin, M., J.-F. Lavoie, J. Régnière and R. Saint-Amant. 2022. A Web API for weather generation and pest development simulation in North America. Environmental Modelling & Software 157: 105476 doi: [10.1016/j.envsoft.2022.105476](https://doi.org/10.1016/j.envsoft.2022.105476) (Open Access)

## How to install it

The biosimclient library is available on [Maven central](https://central.sonatype.com/artifact/io.github.cwfc-ccfb/biosimclient). If your Java project is using gradle, the following line in your build.gradle file will automatically import the library:

```
implementation group: 'io.github.cwfc-ccfb', name: 'biosimclient', version: '[1.1.2,)'    
```

**IMPORTANT:** You can force gradle to import a particular version through the version parameter. In this case, the version to be imported the latest version after 1.1.2.

## How to use it

The entry point for the Java client is the BioSimClient class. It contains the following static methods:

Method name | Description 
---------- | ---------- 
generateWeather | Generate meteorological time series and analyze them using a particular model
getNormals | Provide monthly normals, which can be aggregated over some months
getAnnualNormals | Provide annual normals
getMonthlyNormals | Provide monthly normals without any aggregation
getModelList | Provide the list of available models
getModelHelp | Provide the information about a particular model
getModelDefaultParameters | Provide the default parameter values for a particular model   

### Example of climatic data

In the following example, the method getClimaticAnnual implements the BioSimClient static method generateWeather: 

~~~Java
	public BioSimDataSet getClimaticAnnual(double latDeg, double longDeg, double elevM) throws Exception {
		BioSimPlot plot = new BioSimPlotImpl(latDeg, longDeg, elevM);
		String modelName = "Climatic_Annual";
        
		LinkedHashMap<String, Object> outputMap = BioSimClient.generateWeather(2000, // start date
				2010, // end date
				Arrays.asList(new BioSimPlot[] {plot}), // the list of plots to be processed
				null, // the RCP (by default RCP 4.5)
				null, // the climate model (by default RCM4)
				Arrays.asList(new String[]{modelName}),	// the list of models to be processed
				null); // no additional parameter

		Object outputForThisModel = outputMap.get(modelName);
		if (outputForThisModel instanceof Exception) {
			throw (Exception) outputForThisModel;	// if the model failed somehow
		} else {
			LinkedHashMap<BioSimPlot, BioSimDataSet> dsMap = (LinkedHashMap) outputForThisModel;
			BioSimDataSet ds = dsMap.get(plot);
			return ds;
		}
	}
~~~

In this particular case, the method uses the "Climatic_Annual" model to process the meteorological time series for the location specified in the method signature. The complete list of models is available [here](https://sourceforge.net/p/mrnfforesttools/biosimclient/wiki/BioSIM-R/#list-of-available-models). The time span is hardcoded (e.g. from 2000 to 2010), but it could be added to the signature. Moreover, the BioSimPlot interface could be implemented and passed directly to the method instead of having three double signature.

## Java documentation

The Java documentation of the biosimclient library is available [here](https://mrnfforesttools.sourceforge.io/biosimclient/javadoc/).



