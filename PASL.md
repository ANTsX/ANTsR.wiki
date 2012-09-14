Calculate CBF from PASL data

pasl.nii.gz = a time series of control / label data

m0.nii.gz = a time series ( 1 time point is fine ) of M0 acquisition

**Commands to run**

library( "ANTsR" )

source( "${ANTsR_PATH}/R/cbf_pasl_robust.R" ) # This prevents bug that is being examined now

cbf <- cbf_pasl_robust( "pasl.nii.gz", "M0.nii.gz", labelfirst=0 )

antsImageWrite( cbf, "pasl_cbf.nii.gz" )

