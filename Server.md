### DB entity class 구현 시 Definite Assignment Assertions 사용
nullable한 column은 아래와 같이 두가지 방법이 있다.
하지만, typeorm 의 create, save등의 함수 사용 시, nullable 은 null이 되어 리턴되기 때문에,
일관성 유지를 위해 1안을 사용하였다.

#### Definite Assignment Assertions 사용
```ts
  @Column({ type: "text", nullable: true })
  thumbnailRelativePath!: Nullable<string>;
```

#### Optional(?) 사용
```ts
  @Column({ type: "text", nullable: true })
  thumbnailRelativePath?: string;
```