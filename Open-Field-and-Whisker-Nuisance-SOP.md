# Open Field and Whisker Nuisance protocol (v2)

Written 5/29/2025 Noah Milman (v1); edited 6/15/2026 Jasmine Loeung (v2)

Goal: Assess general locomotion and sensory sensitivity, in particular with respect to whisker stimulation.
Experimental parameters to hold constant:
1. Room lux, set at ______ above open field arenas
1. Days post injection (dpi), ideally this protocol is done after a social investigation recording, so between 3-6 dpi
1. Animal handling – use a glass cup to place animals in the open field arena 

## Equipment needed
1. MedAssociates Open field box (sensory beam parameters: height of sensor beam 1 (one hole, 2 ½ inches), height of sensory beam 2 (5 holes, 4 inches to top))
1. Fusion software (version 6), with experiment set for 5 phases of 20 min trials (20 min open field, 5 min sham session, trial 1 (5min), trial 2 (5min), trial 3 (5min), plus buffer time (~3min).
1. Go pro camera facing open field box with experimenter’s hand/stick in frame throughout box’s space. Only need to record Whisker Nuisance (WN) portion of experiment (20min)
1. Surgical sticks (two connected lengthwise with tape)
1. Easily accessible/visible stopwatch/timer to know when to start each trial
1. 70% ethanol for cleaning the box and a glass cup to pick up and transfer animals

## Resources/Original protocols:

A.	[Biol Protocol 2019](https://pubmed.ncbi.nlm.nih.gov/33654838/)
Useful for general setup and scoring of behavior (note duration varies from our protocol) 

<img width="834" height="220" alt="image" src="https://github.com/user-attachments/assets/9a8e2074-84b7-424f-950b-a2d965b48851" />

B.	[Balasco et al., 2021](https://academic.oup.com/cercor/article/32/14/3042/6430469?login=false): Abnormal whisker-dependent behaviors and altered cortico-hippocampal connectivity in Shank3b-/- mice (ASD mouse model)

1. Four behaviors scored: freezing, guarded behavior, evasion and response to stick
1. Importantly demonstrates the sham session as in proximity to animals head **but no contact**

They see differences in evasion in trial one and climbing in trial 3, it is unlikely we will see climbing, so I vote for two trials only. Their molecular data suggests hypoactivity following whisker nuisance which is consistent with reduced evasion (less bothered?)

<img width="858" height="900" alt="image" src="https://github.com/user-attachments/assets/972d3489-183d-4abc-b559-ee71ffe7b1cb" />

C.	[Chelini et al 2019](https://pubmed.ncbi.nlm.nih.gov/30593497/): 
1. Used composite score of whisker nuisance test which demonstrates a habituation to the testing (less bothered by stick over trials). Again supports doing fewer trials, assuming signal exists early on? I guess the knockout animals breathed more during trials???

<img width="793" height="831" alt="image" src="https://github.com/user-attachments/assets/c0c3bbef-cfbf-476a-b7b9-4a39a6d07479" />

D.	[McNamara et al., J Neurotrauma, 2010](https://pubmed.ncbi.nlm.nih.gov/20067394/)
Original paper to describe this test. They demonstrate a few key findings:

1. They show a time course post TBI whereby this nuisance continues. Probably unimportant for our protocol but convincing that it has reliability in that domain. 
1. Corticosterone is increased among TBI mice who undergo the whisker nuisance test but not sham animals (confirms it is indeed stressful, but maybe only to certain groups)
1. What I really like is they show inter-rater reliability of their scoring. Considering this test seems pretty damn arbitrary, it will be important for us to at least do this internally when we begin scoring the videos!

Proposed Protocol (est. total time for 4 animals with one experimenter: 3hr 15 minutes, and two animals one experimenter 2 hours ), adapted from: https://bio-protocol.org/en/bpdetail?id=3331&type=0

<img width="1028" height="474" alt="image" src="https://github.com/user-attachments/assets/ce3d2770-b702-47b5-857e-691e408514e6" />

## Adapted Protocol

1. Set up Fusion and open field box(es) according to saved Fusion file and go pro with appropriate field of view.
1. Clean box thoroughly with 70% ethanol, including sidewalls.
1. Confirm room lux _______.
1. Bring cages into 644, habituate for a minimum of 30 minutes.
1. Transfer animal(s) into Open Field chamber for 20 minute trial (leave room).
1. Return to room, start recording on go pro camera.
1. Start the next phase on Fusion. 
1. Stand behind the table, begin a 5 minute timer.
1. Place stick near animal’s head, waving it as you would for remaining trials, **but do not touch them**. Continue for 5 minutes and abort the phase on Fusion to save and close the file. Start the next phase when ready to begin the next trial.
1. Start trial 1, touch stick to animal’s whiskers
1. 1. Use rhythmic movements to bend the middle of the whiskers and alternate the whisker stimulation (about 3 seconds in duration) for each side of the mouse’s snout.
1. Take a minute break to rest your hand.
1. Repeat step 9, this is trial 2 (5 minutes).
1. Transfer animal into new cage (do not return animal to homecage with a sibling who has not been tested). Note their weight, earmark (for identification), and number of fecal matter in the cage.
1. Repeat for remaining animals.

Scoring (to be done in Solomon coder) – likely need to adapt this
https://bio-protocol.org/en/bpdetail?id=3331&type=0

## Processing Code
```
% process Whisker Nuisance experiment using Solomon Coder
% August 2025
% Noah Milman

%% read in unblinding code

%% read in folder containing .csv output files

% Step 1: Read in folder of .csv files from Solomon coder containing 
% raw scoring data. Requires input of a folder containing individual files formatted with
% chronological order. i.e. File 1 = "1_AnimalID", File 6 = "6_AnimalID"
% if your .csv file contain the whole recording, you can skip the contenating step,
% and go to Step 3 where you analyze a single file

% pick the folder containing KeyStroke .csv files of cohort to Import'
% ask user:
% disp('Select the folder containing individual KeyStroke .csv files of cohort to Import, these should be "VideoNum_AnimalID" ');
% PathName1 = uigetdir(pwd,'Select the folder containing individual KeyStroke .csv files of cohort to Import');
% manually set:
PathName1 = '/Users/milma/Documents/OHSU/SHARP/Voles/Behavior/OpenField-WhiskerNuisance/v044_adults/post-inj-s1bf-pilot-Solomon-OutputCSV';
% read in the individual keystrokes (KS):
inputKSFiles = dir([PathName1 '/*.csv']); %reads in all the KS files in that folder

% find number of unique animals in the cohort based on animal IDs:
% this requires your filenames to be STANDARD format
% "VideoNum_AnimalID.csv" with each animal ID having a unique name
for i = 1:length(inputKSFiles)
   animalIDs{i} =  extractBetween(inputKSFiles(i).name, "2025_", "_Box"); % cohorts 1-4
end

uniIDs = unique(string(animalIDs));
numAnimals = length(uniIDs); 

% read in unblind code for steps 2 and 3:
opts = spreadsheetImportOptions("NumVariables", 21);

% Specify sheet and range
opts.Sheet = "unblindsheet";
opts.DataRange = "A2:U23";

% Specify column names and types
opts.VariableNames = ["Date", "Time", "Type", "Lux", "BoxNum", "condition", "dpi", "BatchID", "Cage", "AnimalID", "fullID", "Sex", "DOB", "Age", "Group", "Housing", "GroupHousing", "Weightg", "Part", "PoopCount", "Notes"];
opts.VariableTypes = ["datetime", "double", "string", "double", "double", "string", "double", "double", "string", "string", "string", "string", "string", "string", "string", "string", "string", "double", "double", "double", "string"];

% Specify variable properties
opts = setvaropts(opts, ["fullID", "DOB", "Age", "Group", "Housing", "GroupHousing", "Notes"], "WhitespaceRule", "preserve");
opts = setvaropts(opts, ["Type", "condition", "Cage", "AnimalID", "fullID", "Sex", "DOB", "Age", "Group", "Housing", "GroupHousing", "Notes"], "EmptyFieldRule", "auto");
opts = setvaropts(opts, "Date", "InputFormat", "");

% Import the data
unblind_code_raw = readtable("/Users/milma/Documents/OHSU/SHARP/Voles/Behavior/OpenField-WhiskerNuisance/v044_OF_WN-runsheet.xlsx", opts, "UseExcel", false);

unblind_code = table2struct(unblind_code_raw);

% relay to user that the script works for a particular scoring file
warning('the following parameters are based on the Solomon Coder File (WhiskerNuisance_v2.bcf) with 4 columns: Time, Default, Active, Immobile, if you scoring sheet looks different,  you cannot use this code as written')

% Set up the Import Options and import the data
opts = delimitedTextImportOptions("NumVariables", 4);

% Specify range and delimiter, cut off header!
opts.DataLines = [2, Inf];
opts.Delimiter = ",";

% Specify column names and types
opts.VariableNames = ["Time", "Default", "Active", "Immobile"];
opts.SelectedVariableNames = ["Time", "Default", "Active", "Immobile"];
opts.VariableTypes = ["string", "string", "string", "string"];

% Specify file level properties
opts.ExtraColumnsRule = "ignore";
opts.EmptyLineRule = "read";

% Specify variable properties
opts = setvaropts(opts, ["Default", "Active", "Immobile"], "WhitespaceRule", "preserve");
opts = setvaropts(opts, ["Default", "Active", "Immobile"], "EmptyFieldRule", "auto");
%%
% loop by each animal
for c = 1:numAnimals
    % ID which animal you're working with
    curr_animal = uniIDs(c);

    % which indices in the filepath you're working with:
    curr_animal_idx = find(strcmp(string(animalIDs), curr_animal));

    % loop thru individual animal files to generate concatenated csv.
        for x = 1:length(curr_animal_idx)

            % Import the data from current keystroke file
            tbl = readtable(fullfile(PathName1, inputKSFiles(curr_animal_idx(x)).name), opts);
            
            % Convert to output type
            Time = tbl.Time;
            Trial = string(tbl.Default);
            Active = string(tbl.Active);
            Immobile = string(tbl.Immobile);

            % remove parenthesis (letter) in the keystroke to make this code
            % work with different people's preferred keys 
            hasParen = any(contains(Active, ' ('));

            if hasParen == 1
                Active = extractBefore(Active, ' (');
                Immobile = extractBefore(Immobile, ' (');
            end

            % convert Time into double, if necessary
            if isa(Time,'string')
                Time = str2double(Time);
            end

            % calculate sampling frequency of Keystroke file based on Time
            % variable. This must be consistent between files. For now we
            % assume it is 5 samples per second.
            fs = round(1 / mean(diff(Time))); 

            if fs ~= 5
              error('Mismatched sampling frequency, verify coding sheet has consistent fs');
            end

            
        end

        %% Step 3b - analyze combinations of keystrokes to evaluate behavior
    % build a structure containing outputs
    % NOTE all these strings are case-sensitive, so if your files do not
    % match these words, you will be unable to score properly!

            % find idx of each trial type
            trial1_idx = find(Trial == "Trial 1 Start");
            trial2_idx = find(Trial == "Trial 2 Start");
            trial3_idx = find(Trial == "Trial 3 Start");

            % crop each trial to 5 minutes (5fps * 60 * 5 = 1500)
            five_crop = fs * 60 * 5;
            if length(trial1_idx) > five_crop
                trial1_idx = trial1_idx(1:five_crop);
            end
            if length(trial2_idx) > five_crop
                trial2_idx = trial2_idx(1:five_crop);
            end
            if length(trial3_idx) > five_crop
                trial3_idx = trial3_idx(1:five_crop);
            end

            % combine all the trial idx to an eligible list of indices
            relevant_idx = [trial1_idx; trial2_idx; trial3_idx];

            warning("this unblinding requires a specific organization of unblind sheet, take caution and double check")
            temp = struct2cell(unblind_code);
            ub_ids = string(temp(11,:));
            relevant_animal_idx = find(strcmp(ub_ids, curr_animal));

            behavior(c).animalID = unblind_code(relevant_animal_idx).fullID;
            behavior(c).condition = unblind_code(relevant_animal_idx).condition;

            % Active Indices
            evasion_idx = find(Active == 'Evasion');
            rearing_idx = find(Active == 'Rearing');
            stick_idx = find(Active == 'Stick');
            active_idx = [evasion_idx;rearing_idx;stick_idx];

            % Immobile Indices
            still_idx = find(Immobile == 'Still');
            auto_idx = find(Immobile == 'Auto-grooming');
            immobile_idx = [still_idx;auto_idx];


            behavior(c).prop_active = sum(ismember(active_idx,relevant_idx)) / length(relevant_idx) * 100;
            behavior(c).prop_immobile = sum(ismember(immobile_idx,relevant_idx)) / length(relevant_idx) * 100;

            % now do this trial by trial
            % Trial 1
            behavior(c).prop_active_T1 = sum(ismember(active_idx, trial1_idx)) / length(trial1_idx) * 100;
            behavior(c).prop_immobile_T1 = sum(ismember(immobile_idx, trial1_idx)) / length(trial1_idx) * 100;
            behavior(c).prop_evasion_T1 = sum(ismember(evasion_idx, trial1_idx)) / length(trial1_idx) * 100;
            behavior(c).prop_rearing_T1 = sum(ismember(rearing_idx, trial1_idx)) / length(trial1_idx) * 100;
            behavior(c).prop_stick_T1 = sum(ismember(stick_idx, trial1_idx)) / length(trial1_idx) * 100;
            behavior(c).prop_still_T1 = sum(ismember(still_idx, trial1_idx)) / length(trial1_idx) * 100;
            behavior(c).prop_auto_T1 = sum(ismember(auto_idx, trial1_idx)) / length(trial1_idx) * 100;

            % Trial 2
            behavior(c).prop_active_T2 = sum(ismember(active_idx, trial2_idx)) / length(trial2_idx) * 100;
            behavior(c).prop_immobile_T2 = sum(ismember(immobile_idx, trial2_idx)) / length(trial2_idx) * 100;
            behavior(c).prop_evasion_T2 = sum(ismember(evasion_idx, trial2_idx)) / length(trial2_idx) * 100;
            behavior(c).prop_rearing_T2 = sum(ismember(rearing_idx, trial2_idx)) / length(trial2_idx) * 100;
            behavior(c).prop_stick_T2 = sum(ismember(stick_idx, trial2_idx)) / length(trial2_idx) * 100;
            behavior(c).prop_still_T2 = sum(ismember(still_idx, trial2_idx)) / length(trial2_idx) * 100;
            behavior(c).prop_auto_T2 = sum(ismember(auto_idx, trial2_idx)) / length(trial2_idx) * 100;

            % Trial 3
            behavior(c).prop_active_T3 = sum(ismember(active_idx, trial3_idx)) / length(trial3_idx) * 100;
            behavior(c).prop_immobile_T3 = sum(ismember(immobile_idx, trial3_idx)) / length(trial3_idx) * 100;
            behavior(c).prop_evasion_T3 = sum(ismember(evasion_idx, trial3_idx)) / length(trial3_idx) * 100;
            behavior(c).prop_rearing_T3 = sum(ismember(rearing_idx, trial3_idx)) / length(trial3_idx) * 100;
            behavior(c).prop_stick_T3 = sum(ismember(stick_idx, trial3_idx)) / length(trial3_idx) * 100;
            behavior(c).prop_still_T3 = sum(ismember(still_idx, trial3_idx)) / length(trial3_idx) * 100;
            behavior(c).prop_auto_T3 = sum(ismember(auto_idx, trial3_idx)) / length(trial3_idx) * 100;

            % clear variables relevant to a given recording
            clear tbl Time Trial Active Immobile evasion_idx rearing_idx stick_idx still_idx auto_idx active_idx immobile-idx

end
```