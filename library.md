The javatools parser and writer can be used as libraries in other Java programs to read or write NMReDATA files. The relevant classes are in the folder src/lib within the repository. In releases, there is a "library" release, which gives the code as a zip file, containing nmredata.jar and some other jars needed to run the code.

The reader/writer uses the classes from the [jcamp dx](https://sourceforge.net/projects/jcamp-dx/) project and the [Chemistry Development Kit](https://github.com/cdk) as an object model, so NMReDATA files are read into those classes and written from them. For reading an NMReDATA file, example code is this:

`NmredataReader reader = new NmredataReader(new FileInputStream(args[0]));
NmreData data = reader.read();`

The NmreData object then contains an IAtomContainer (CDK) object and a list of Spectrum (jcamp-dx) objects. Usage of those objects is demonstrated by this code from the javatools test package:

`        Assert.assertEquals(7, data.getMolecule().getAtomCount());
        Assert.assertEquals(7, data.getMolecule().getBondCount());
        Assert.assertEquals(6, data.getSpectra().size());
        Assert.assertEquals(3, ((NMRSpectrum)data.getSpectra().get(0)).getPeakTable().length);
        Assert.assertEquals(3, ((AtomReference)((NMRSpectrum)data.getSpectra().get(0)).getAssignments()[2].getTargets()[0]).getAtomNumber());
        Assert.assertEquals(5, ((AtomReference)((NMRSpectrum)data.getSpectra().get(0)).getAssignments()[2].getTargets()[1]).getAtomNumber());`