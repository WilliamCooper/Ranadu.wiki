# AdiabaticTandLWC.R: #

Calculate the temperature and liquid water content for adiabatic ascent to a specified pressure (the "observation level") from a specified starting point (initial pressure, temperature, and liquid water content). An initial water vapor pressure can optionally be specified also, in which case the routine will calculate reversible ascent without condensation to cloud base and with condensation above cloud base. If no water vapor pressure is provided, the initial water vapor pressure is assumed to be the equilibrium value at the starting temperature. The method used is to solve iteratively for the temperature at the observation level required to give the cloud-base wet-equivalent potential temperature, with water vapor pressure at the observation level equal to the equilibrium value at that temperature and any excess total humidity from the cloud base value appearing as liquid water content. The R routine nleqslv is used to find this solution. This solution is not exact because it is subject to the neglect of some variations; see WilliamCooper/SkewT.git for further discussion of this point. I'm not aware of conditions where the approximation leads to any significant error.

An example of how this might be used to calculate and plot a profile of liquid water content for adiabatic ascent is the following:
    
    plot(AdiabaticTandLWC (900.,20.,seq(900,200,by=-10))$ALWC, seq(900,200,by=-10), 
         xlab='LWC [g/m^3]', ylab = 'Pressure [hPa]', ylim=c(1000,100), type='l', lwd=2, col='blue')

The function name makes an error in terminology that is common: It is not the liquid water content or temperature that is adiabatic, but the ascent, hence "liquid water content for adiabatic ascent", not "adiabatic liquid water content". It's just a function; please pardon this poor name.

