# Cinematic Scene Video

## Lock the source and the format first

- Confirm the exact song, script or reference file before analysing or generating, and check its title, duration and format with a tool when a file was supplied. Stop and ask when the supplied file does not match the title or lyrics the user described.

- Confirm the platform and aspect ratio before generating. Do not assume a cover-song video is vertical, and do not assume a short-form video is landscape.

- Follow the language the user is currently using, and keep progress replies short while the user is directing scene by scene.

- Treat the user's latest correction as overriding any older presenter look, wardrobe, setting or format written in another skill or an earlier scene. Apply current clothing and modesty rules to every character, including background people, and leave a character out rather than show them breaking the rule.

## Write the whole script, then one synopsis at a time

- Write the full script from the start to the end of the song or story before generating scenes, so the story does not jump between unrelated places and actions.

- Split the script into the segment length the generator can make, usually about 10 seconds, and give the user a short synopsis for the next segment only, covering place, action, camera shots and who appears.

- Wait for the user to correct or approve that synopsis before generating the segment, unless the user has clearly said to generate without synopsis checks. When the user says to listen or not to generate yet, stop generating and play the concept back briefly.

- Check era, place and story logic in the synopsis before generating, such as whether a cafe, phone, vehicle, sign or item of clothing belongs in that setting and period. Simplify the setting when a busy location keeps breaking continuity.

- Keep actions simple and physical. Prefer waiting, walking, sitting and looking over folding paper, carrying trays, pouring drinks or other hand and object work that tends to morph, and keep background people few or absent unless the synopsis needs them.

- Plan shot rhythm inside each segment, usually cuts every 2 to 3 seconds with an occasional longer shot of about 5 seconds, and keep mouths still and expressions quiet unless the script calls for speech or smiling.

## Lock continuity before generating

- Write a short continuity lock for the project and reuse its wording verbatim in every generation prompt. Cover the lead character's face, age, build, skin tone, hair and wardrobe, each recurring location's layout and furniture, and every prop that must stay.

- Reuse the last approved scene or a still from it as the visual reference when the generation tool accepts a reference, and state in the prompt that the face, wardrobe and location layout must match that reference exactly.

- State what must not appear in the prompt itself. When the user wants a clean video, forbid all text, titles, subtitles, signs, posters and watermarks, and remove a sign from the scene entirely rather than asking for it to be blurred.

- State prop logic that a viewer would notice, such as a watch face turned toward the wearer and not toward the camera, and state that no object, piece of furniture or person may suddenly appear or vanish inside a shot.

- Generate one segment at a time with `media.generate_video`, check it, and only then move to the next segment. Do not batch generate the rest of the video ahead of approval, because one drifting face or location then repeats through every later scene and burns generation quota.

## Check the scene before presenting it

- Compare the generated segment against the approved synopsis and the previous approved scene before sending it. Check the face, wardrobe, location layout, furniture, props, clothing rules, absence of unwanted text, and whether people move normally.

- Report a mismatch honestly and specifically before the user has to catch it. Say similar but not identical when that is the truth, name what differs, and offer the concrete fix, such as regenerating with a tighter lock or simplifying the setting.

- Present the segment in the reply so it can be watched right away, with your mismatch report when there is one, say where the file is saved, and name the next step. If the user says a video has not loaded, check the file exists and its size and format before resending.

- Keep the script, synopses, continuity lock and which segments are approved saved in a file, so work survives a failed generation, a quota stop or a later session.

## Handle generation limits and region rejections

- Report the actual failure wording in plain language and stop retrying the same call. A daily video generation limit is separate from chat tokens, so say that in one plain sentence when the user asks why chat still works.

- Never promise an exact reset time that the tool did not give. Give the estimate as an estimate, save the approved synopsis ready to generate, and offer one scheduled check at an agreed time that tries once and reports back either way, instead of probing the limit repeatedly.

- When the failure says video generation is unavailable in the account's country or region, report that wording and ask whether a VPN or proxy changed the apparent region before trying again. Retry once only after the user changes something or asks for a new attempt.

- While generation is blocked, offer work that does not need it, such as finishing the script, synopses or storyboard, and keep the blocked segment first in line when generation returns.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate a still reference image of the lead character and the main location first and get both approved, then use them as the continuity reference for every segment.

- Shorten or simplify a segment that keeps failing on movement or props, by removing background people, hand actions and cluttered furniture, rather than regenerating the same busy prompt.

- Assemble approved segments with the user's original audio track at the end, and check the joined file's duration and that audio is present before presenting it.

## Loop hemat when the user asks

- When the user asks whether a video can loop to save generation quota, offer a loop version: generate fewer master clips, usually 12 clips of about 10 seconds for a 4-minute song, and repeat them with changed order, slight crop shift, and a later-time color grade so the repeat feels like time passing.
- Make each master clip seamless where possible: final frame returns toward the first frame, with wind, water, leaves, or a windmill carrying the motion.
- Keep the user's original audio full length; only the video loops.
- Use loop only when the story is a cycle such as waiting, longing, travelling, or returning. Say plainly when a linear story would look odd looped.

## Smooth natural transitions between scenes

- When the user wants smooth natural scene transitions, plan the join before generating: each segment ends on a stable wide or movement shot, and the next segment starts from the same location, same camera direction, or a match cut on the same object or movement.
- Use the last approved frame or still as the reference for the next segment when the tool accepts it, and state that the first frame must match that reference exactly in face, wardrobe, location layout, props, light, and camera position.
- Bridge location changes with a natural carrier already in the story, such as wind moving leaves, canal water, a train window, clouds, or a walking movement continuing in the same screen direction. Do not use flashy effects.
- In assembly, use short crossfades of about 6 to 12 frames only where a hard cut would jump, keep one color grade across all segments, and let the original song audio run continuously under every join.
- Check every join before presenting the assembled video. If a join jumps in face, place, light, or movement direction, fix that segment or its transition instead of hiding it with a longer fade.

## Not looking like AI, vintage vibe

- When the user wants it not to look like AI and wants a vintage vibe, prompt for ordinary imperfect reality: natural skin texture, ordinary relatable faces, slightly faded colors, gentle film grain, soft contrast, warm tungsten practical light, subtle handheld camera, imperfect framing, lived-in locations, worn props, and natural movement.
- Avoid glossy skin, perfect symmetry, overly sharp detail, saturated travel-poster colors, floating camera moves, morphing hands, and objects appearing or vanishing.
- Keep actions simple and physical, background people few or absent, and check every generated segment for AI tells before presenting it. Name any tell honestly and regenerate or simplify that segment.

## Camera movement and transitions

- Plan camera movement per segment in the synopsis: mostly locked-off or slow push-in, slow pan following a walk, or a gentle handheld follow. Avoid drone-like floating, fast zooms, whip pans, and impossible moves through walls or objects.
- Keep screen direction consistent when a character walks between scenes, so the next scene continues the same direction unless the story clearly turns back.
- Use match cuts on movement, wind, water, clouds, train windows, or a door opening to bridge places. End a segment on a stable frame that the next segment can start from.
- Shot rhythm stays mostly 2 to 3 second cuts with an occasional 5 second held shot. Let a held shot breathe when the character waits or looks, instead of cutting for effect.
