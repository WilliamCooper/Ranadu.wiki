Welcome to the Ranadu wiki!

The functions in this package provide R access to the netCDF files produced by the NCAR/EOL Research Aviation Facility. Those files contain measurements made in field campaigns that use the NSF research aircraft operated by NCAR, consisting of a C-130 and a Gulfstream V. A list of recent projects is available at <http://www.eol.ucar.edu/all-field-projects-and-deployments/>, and data requests can be made via links on that page.

The standard data archives consist of netCDF files that contain a set of measurements each second during a flight. The Ranadu functions produce R data.frames containing subsets of those measurements and then facilitate plotting and analyses using those data.frames. [[This link | Ranadu-functions]] provides a list of the functions. There are several groups that serve different purposes:

1. Functions for data access: getNetCDF(), standardVariables(), setVariableList(), TimeRoutines()

1. Functions that implement calculation algorithms for derived measurements: TrueAirspeed(), WindProcessor(), PitchCorrection(), AirTemperature(), DPfromE(), PCorFunction() and others

1. Convenience functions for plots: plotTrack(), plotWAC(), skewT()

1. Utilities for handling and examining data: makeNetCDF(), TellAbout(), ValueOf(), getAttributes()

1. Miscellaneous functions for analysis: DemingFit(), LagrangeInterpolation(), binStats()

When data.frames are created, global attributes in the netCDF file become attributes of the generated data.frame and variable attributes in the netCDF file are associated with column variables in the data.frame. Other information in the netCDF file is also stored with the data.frame, so the data.frame becomes a full representation of the netCDF file and complete netCDF files can be re-generated from the data.frames. However, usually data.frames are generated with only subsets of the data needed for particular analysis routines. They therefore can be small and suitable for archiving with analysis projects to document the data as used for the project.

Because these functions are assembled into an R package, they each have associated usage information. This wiki is intended to provide additional information regarding the basis for the algorithms used, the limitations of the functions, and more general documentation. Some of the functions (will) have their own pages for this information.