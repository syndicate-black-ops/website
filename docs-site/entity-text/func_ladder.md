A `func_ladder` is a brush players can climb by moving forward into it and looking up or down. The brush isn't drawn
and isn't solid.

## Notes

- With **Move with**, players can climb the ladder wherever its parent moves it. A ladder that its parent turns can only
  be climbed as if it still faced the way it does in the editor

## See also

- [`func_wall`](func_wall.md) - a brush that is solid
- [func_ladder on TWHL](https://twhl.info/wiki/page/func_ladder) - the Half-Life entity

## Changes since 1.38

- Fixed players not being able to climb a `func_ladder` that was moved or has an origin brush
