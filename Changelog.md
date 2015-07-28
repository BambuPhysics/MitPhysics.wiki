## July 25, 2015
* python config for IdMods
* new module EventCategoryMod
* jet energy correction for real data

Python configurations: Using the new feature in MitAna master (will be Mit_042 soon) to set data/MC flags automatically from the central analysis object. <br>
Jet energy correction: Was not compatible with L2L3Residual. Now fixed but the protection against setting up corrections in wrong order is lost. <br>
EventCategoryMod: Use to filter out events based on an NFArrBool. Assuming post-skim usage.

## July 24, 2015
* new module PuppiMod

## July 17, 2015
* Mods/JetIdMod (python)
* Mods/PFTauIdMod

JetIdMod: The switch UseClassicBetaForMVA was set to True, which is a setting for Bambu files produced from MiniAOD. Reverted it to False. <br>
PFTauIdMod: Previously could only cut at 0.5 for all discriminators. Added a possibility to choose arbitrary cuts, so that e.g. raw isolation can be used.

## July 16, 2015 - 2
* Mods/GeneratorMod

Guillelmo cleaned up some obsolete histograms. Status 2 and 3 are no longer used; instead using kIsDecayedLeptonHadron (status 2) and kIsHardProcess (status 3) as documented in
http://cmslxr.fnal.gov/lxr/source/DataFormats/HepMCCandidate/interface/GenStatusFlags.h?v=CMSSW_7_4_6
Currently mithep::MCParticle does not have the corresponding enum defined. Therefore bare numbers (1 and 7) are used, which obviously diminishes code readability.. 

## July 16, 2015
* Mods/SeparatePileUpMod
* Mods/IdMod <- {Electron,Muon,PFTau,Jet,Photon}IdMod

PUMod: Getter for configuration parameters <br>
IdMod: OutputName now an independent member variable

## July 15, 2015
* Mods/MuonIdMod

Fixed bug in MuonIdMod (PassType function)

## July 14, 2015
* Mods/python

Added default python configurations for some of the modules in Mods

## July 7, 2015
* Mods/MetCorrectionMod
* Mods/JetIdMod
* Mods/JetCorrectionMod

Big disruptive changes in the implementation and interface