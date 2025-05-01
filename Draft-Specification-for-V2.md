- Make bit assignment customizable
  - BitsTime = 63 - BitsMachineID - BitsSequence
  - BitsMachineID > 0
  - BitsSequence > 0
  - BitsMachineID + BitsSequence < 32

- Make the time unit customizable

```go
type Settings struct {
	StartTime      time.Time
	TimeUnit       time.Duration
	MachineID      func() (int, error)
	CheckMachineID func(int) bool
	BitsMachineID  int
	BitsSequence   int
}
```

- Remove `NewSonyflake`
  - Use `New` instead

```go
func New(st Settings) (*Sonyflake, error)
func NewSonyflake(st Settings) *Sonyflake
```

- `NextID` returns `int64` instead of `uint64`

```go
func (sf *Sonyflake) NextID() (int64, error)
```
