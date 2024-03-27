this addon manages job priorities in The Omega Protocol (Ultimate).<br>
various notifications are provided with images and sounds.<br>
the basic mechanics strategy assumes the following URL.<br>
[basic mechanics strategy]( https://ffxiv.link/088008)<br>

***

**■notes**<br>
the author only knows mechanics strategies that are mainly used in Japan.<br>
therefore, if this add-on is used by non-Japanese people, there is a possibility that incorrect voice notifications will be given.<br>

***

**■require**<br>
1.TensorCore<br>
2.Argus<br>

***

**■installation**<br>
place the downloaded and unzipped JobPriorityManager folder inside the LuaMods folder.<br>

***

**■main window**<br>
![mainwindow](https://github.com/anonffxiv/JobPriorityManager/assets/161284069/d7519a28-d4df-4293-8d95-7242086e9dbc)<br>
1.set party position button<br>
open set party position window<br>
2.select language button<br>
JP, Japanese voice notifications. EN, English voice notifications.<br>
3.record battle data logs check box<br>
_**in order to use the feature of this add-on on the TOP, this checkbox must be checked**_.<br>
also, if this checkbox is checked, various battle data will be recorded regardless of the content.<br>
4.show notice window check box<br>
show notice window. _**if you want to receive various notifications from this add-on on TOP, you need to have the notice window displayed**_.<br>
5.timeline<br>
display the timeline.<br>
this will only display P1, P2, P3, and P6.<br>
this is basically a gauge representing the time until the channeling starts.<br>
atomic ray, laser shower, ion efflux, run: ****mi* displays the time it takes to complete its channeling.<br>

***

**■set party position window**<br>
![partypositionwindow](https://github.com/anonffxiv/JobPriorityManager/assets/161284069/4a1356b9-3b52-46ff-97ca-6c3154bd7b3c)<br>
1.oversampled wave cannon order check box<br>
when this is checked, the order of oversampled wave cannon is MTSTD1D2D3D4H1H2. if not, it is H1MTSTD1D2D3D4H2.<br>
2.clear button<br>
clears the currently set jobs<br>
3.save party position button<br>
saves the currently set jobs as the default party.<br>
also, saved party will be automatically loaded when you start this add-on.<br>
4.load default position.<br>
load a saved party.<br>
5.set jobs for P1 pantokrator button<br>
open phase1 pantokrator window.<br>
6.set phase2 position button<br>
open set party position for phase2 window.<br>

the jobs selected in this window must be in the order MTSTH1H2D1D2D3D4.<br>
also, job duplication is not supported.<br>

***

**■phase1 pantokrator window**<br>
![pantokrator](https://github.com/anonffxiv/JobPriorityManager/assets/161284069/b998a78c-9ac3-4741-b820-f3d4147eedae)<br>
select the jobs for which you should check for duplicate debuffs in pantokrator.<br>

***

**■set party position for phase2 window**<br>
![phase2](https://github.com/anonffxiv/JobPriorityManager/assets/161284069/f89e7e7f-a8ee-46cc-8e53-d88abd65d123)<br>

for example.<br>
![ダウンロード](https://github.com/anonffxiv/JobPriorityManager/assets/161284069/6a3ddb10-ebd3-4c29-bd8f-7961a6b762b0)<br>
MT=DRK,ST=PLD,H1=WHM,H2=SCH,D1=DRG,D2=NIN,D3=BRD,D4=SMN<br>

left-side group : H1,MT,D1,D3<br>
right-side group : H2,ST,D2,D4<br>
each in descending order of priority<br>

for example, if DRK and BRD have the same PlayStation marker, BRD will go to the right.<br>

in this case, in this window you need to select D4, D2, ST, H2, D3, D1, MT, H1 in this order.<br>
then it will look like this:<br>
![新しいビットマップ イメージ](https://github.com/anonffxiv/JobPriorityManager/assets/161284069/646c6944-56e2-48be-921d-896a7aa5a47a)<br>
the top row is the right-side group, and the bottom row is the left-side group. from left to right, the order of priority is lowest.<br>

***

**■notifications**<br>
notify by image and sound. The image will be displayed on the notice window.<br>

P1.program loop<br>
a job with the same debuff will be notified with image and sound.<br>

P1.pantokrator<br>
when it needs to be swapped, it will notify you by sound.<br>

P2.party synergy<br>
it will notify you with an image where you should be placed.<br>
also, when the stack markers overlaps on either the left or right side,<br>
a sound will notify you which PlayStation marker should be swapped.<br>

P2-P3.intermission<br>
a sound notification will tell you either stack or spread, and where you are, counting from the left.<br>
this is H1MTSTD1D2D3D4H2 from the left according to the priority determined by set party position window.<br>

P3.hello, world<br>
images will notify you whether red or blue is circle or stack.<br>

P3.oversampled wave cannon<br>
either oversampled or free, also, it will notify you by sound which priority you are in.<br>
also, all jobs with the same debuff as you will be displayed in images according to their priority.<br>

P5.sigma<br>
it will notify you by sound where to go in 8 directions.<br>

P6<br>
the notification changes depending on whether you are marked with a flare marker or not, whether range is marked with a flare marker or not.<br>
this is a notification for non-range jobs<br>