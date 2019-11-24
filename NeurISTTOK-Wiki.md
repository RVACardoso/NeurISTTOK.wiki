Welcome to the NeurISTTOK wiki!

# `class NeurISTTOK`

   Implements the reconstruction of plasma emissivity profiles for the tokamak ISTTOK using a transposed convolutional neural network trained with synthetic data. Its initialization does not require any argument.

* ## `plot_test_detectors()`

   Plots a given test set of top and outer cameras' detector measurements.

   ### Parameters: 
     **test_idx** (int) - Number between 0 and 255 indicating the index of the desired set of detector measurements.
                   
* ## `reconstruct_test_detectors()`

   Reconstructs the emissivity profile corresponding to a given test set of top and outer cameras' detector measurements.

   ### Parameters: 
     **test_idx** (int) - Number between 0 and 255 indicating the index of the desired set of detector measurements.
   ### Returns: 
     * **pred_tomogram** (numpy.ndarray) - Predicted emissivity profile.
     * **pred_detect** (numpy.ndarray) - Detector measurements corresponding to the predicted emissivity profile.

* ## `reconstruct_profile()`

   Reconstructs the emissivity profile corresponding to a particular set of top and outer cameras' detector measurements.

   ### Parameters: 
     **real_detectors** (array-like) - Set of 32 detector measurements obtained from ISTTOK's tomography signals.
   ### Returns: 
     * **pred_tomogram** (numpy.ndarray) - Predicted emissivity profile.
     * **pred_detect** (numpy.ndarray) - Detector measurements corresponding to the predicted emissivity profile.

* ## `profile_evolv()`

   Displays and saves an .mp4 video showing the evolution of ISTTOK's emissivity profile during a specified time window of a particular discharge.

   ### Parameters: 
     * **shot_number** (int) - Considered discharge number.
     * **init_time** (int) - Initial time for the considered time window (unit: us) 
     * **end_time** (int) - Final time for the considered time window (unit: us) 
     * **video_name** (str) - Name assigned to the generated .mp4 video.
