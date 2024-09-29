[Download DMN Model](https://github.com/Gnorion/DMN-Challenges/blob/main/Einstein.dmn)

![image](https://github.com/user-attachments/assets/e1c21e09-e66e-4faf-9413-89bfa4ecaeb8)
```
{solve: function(HOUSES)
  for norwegian in HOUSES return if norwegian=1                                                                         then // 9. the norwegian lives in house 1
  for blue      in HOUSES return if blue=norwegian+1 or blue=norwegian-1                                                then // 14. blue house is next to the norwegian
  for milk      in HOUSES return if milk=3                                                                              then // 8. milk drinker is in the middle house
  for brit      in HOUSES return if brit!=norwegian                                                                     then // brit and norwegian are in different houses
  for red       in HOUSES return if brit = red and red!=blue                                                            then // 1. brit is in the red house
  for swede     in HOUSES return if swede!=norwegian and swede!=brit                                                    then // swede lives in a different house from norwegian and brit                             
  for dog       in HOUSES return if swede = dog                                                                         then // 2. swede owns a dog                                                  
  for green     in HOUSES return if green!=blue and green!=red and red!=blue                                            then // red, green and blue houses are different                      
  for coffee    in HOUSES return if green = coffee and coffee!=milk                                                     then // 5. coffee drinker is in the green house                              
  for white     in HOUSES return if white = green+1 and white!= red and white!=blue and white!=red                      then // 4. white house is to the right of the green house
  for bird      in HOUSES return if bird!=dog                                                                           then // bird and dog live in different houses
  for pallmall  in HOUSES return if bird = pallmall                                                                     then // 6. pallmall smoker owns the bird
  for yellow    in HOUSES return if yellow!=white and yellow!=green and yellow!=red and yellow!=blue                    then // yellow is not white, green, red or blue
  for dunhill   in HOUSES return if yellow = dunhill                                                                    then // 7. dunhill smoker is in the yellow house
  for bluemast  in HOUSES return if bluemast!=pallmall and bluemast!=dunhill                                            then // dunhill, bluemast and pallmall are different houses
  for beer      in HOUSES return if beer = bluemast                                                                     then // 12. beer drinker smokes bluemast
  for german    in HOUSES return if german!=norwegian and german!=brit and german!=swede                                then // german lives in a different hose from norwegian, brit and swede
  for prince    in HOUSES return if prince = german and prince!=bluemast and prince!=dunhill and prince!=pallmall       then // 13. german smokes prince
  for blend     in HOUSES return if blend!=prince and blend!=bluemast and blend!=dunhill and blend!=pallmall            then // each house has a different smoke.
  for water     in HOUSES return if (blend=water+1 or bland=water-1) and water!=milk and water!=coffee and water!=beer  then // 15. blend neighbor drinks water. water, milk, cofee and beer are different houses
  for cat       in HOUSES return if (blend = cat+1 or blend=cat-1) and cat!=dog and cat!=bird                           then // 10. cat is next to the blend smoker
  for horse     in HOUSES return if (horse=dunhill+1 or horse=dunhill-1) and horse!=dog and horse!=cat and horse!=bird  then // 11. horse is next to the dunhill smoker
  for tea       in HOUSES return if tea!=milk and tea!=water and tea!=coffee and tea!=beer                              then // tea, milk, coffee and beer are different
  for dane      in HOUSES return if dane=tea and dane!=norwegian and dane!=brit and dane!=swede and dane!=german        then // 3. dane drinks tea
  for fish      in HOUSES return if fish!=cat and fish!=dog and fish!=bird and fish!=horse                              then // pets are all in different houses
     {solved    : true,
      norwegian : norwegian, brit   : brit,     swede    : swede,     german : german, dane   : dane,
      blue      : blue,      green  : green,    red      : red,       yellow : yellow, white  : white,   
      pallmall  : pallmall,  dunhill: dunhill,  bluemast : bluemast,  prince : prince, blend  : blend,
      beer      : beer,      water  : water,    tea      : tea,       milk   : milk,   coffee : coffee,
      dog       : dog,       bird   : bird,     cat      : cat,       horse  : horse,  fish   : fish
                
    } else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{}else{},
 solution: solve([1,2,3,4,5])                            
}.solution
```