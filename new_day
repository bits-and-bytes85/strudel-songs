setcpm(16)

const piano1 = note("[bb3,c4,f4]!3 [bb3,c4,e4]!3 [bb3,c4,g4]!3 [bb3,c4,f4]!3")
  .s("gm_dulcimer")
  .clip("[0.7 0.6 0.3]!4")
  .release(0.05)
  .lpf(1800)
  .gain(0.7)

const piano2 = note("[bb3,c4,f4]!3 [bb3,c4,e4]!3 [bb3,c4,g4]!3 [bb3,c4,f4]!2 [bb3,c4,e4]")
  .s("gm_dulcimer")
  .clip("[0.7 0.6 0.3]!4")
  .release(0.05)
  .lpf(1800)
  .gain(0.7)

const drums = stack(
  s("bd*8").distort(0.25),    
  s("hh*16").gain("0.1 0.25 0.1 0.2")
).s("9000_sd")


const pad = note("[bb2,f3,c4,f4] [c3,g3,c4,e4] [g2,d3,bb3,g4] [bb2,f3,c4,f4]")
  .s("sawtooth")
  .lpf(1100)
  .release(0.4)
  .room(0.6)
  .gain(0.4)


const harmony = note("[c5,f5]!3 [c5,e5]!3 [c5,g5]!3 [c5,f5]!2 [c5,e5]")
  .s("sawtooth")
  .clip("[0.8 0.6 0.3]!4")
  .release(0.1)
  .lpf(sine.range(1200, 3200).slow(4))
  .delay(0.3)
  .delaytime(0.375)
  .room(0.4)
  .pan(0.65)
  .gain(0.6)


const accent = note("c5 ~@9 f5 e5")
  .s("gm_synth_choir")
  .clip(0.75)
  .release(0.15)
  .delay(0.3)
  .delaytime(0.375)
  .room(0.4)
  .gain(0.5)

// arangement 
drums$:   "<0@16>".pick([drums]).postgain("<0.35@6 0.7@10>")
piano$:   "<0@2 1@14>".pick([piano1, piano2])
pad$:     "<~@2 0@12>".pick([pad])
harmony$: "<~@6 0@10>".pick([harmony])
accent$:  "<~@8 0@8>".pick([accent])
