```javascript
const Theme = () => {
  const ROOT_SIDE_OFFSET = "5vw";
  const COLOR = {
    BACKGROUND_COLOR: "#FFFFFF",
    GRAY: "#52575C",
    BLACK: "#000000",
    BLUE: "#3897f0",
    RED: "#ED4956",
    LIGHT: {
      GRAY: "#A0A4A8",
    },
    DARK: {
      BLUE: "#003569",
      GRAY: "#999",
    },
    TRENDY: {
      BEIGE: "#F2BC79",
      PINK: "#BF545D",
      RED: "#8C0303",
      BLUE: "#0F1926",
    },
  };
  const FONT = {
    FAMILY: {
      MONTSERRAT: "-apple-system,'Montserrat', 'Helvetica Neue', sans-serif",
    },
    SIZE: {
      SMALL: "0.8rem",
      MEDIUM: "1rem",
      LARGE: "1.2rem",
    },
    WEIGHT: {
      THIN: 400,
      BOLD: 600,
    },
    COLOR,
  };

  const DEVICE_BREAKPOINT = {
    mobileS: "320px",
    mobileM: "375px",
    mobileL: "425px",
    tablet: "768px",
    laptop: "1024px",
    laptopL: "1440px",
    desktop: "2560px",
  };

  interface IObject {
    [key: string]: any;
  }
  const mixSubTheme = (
    themeObject: IObject,
    callback: (obj: IObject, entries: { key: string; value: any }) => IObject,
  ) =>
    Object.entries(themeObject).reduce(
      (object, [key, value]) =>
        Object.assign(object, callback(object, { key, value })),
      {},
    );
  //todo: 뎁스가 너무 깊어질 것 같으니 메소드 체이닝으로 바꾸기
  const FONT_STYLES: any = mixSubTheme(FONT.FAMILY, (_familyObj, family) => ({
    [family.key]: mixSubTheme(FONT.SIZE, (_sizeObj, size) => ({
      [size.key]: mixSubTheme(FONT.COLOR, (_colorObj, color) => {
        console.log(_colorObj);
        if (typeof color.value === "string") {
          return {
            [color.key]: `font-family:${family.value};font-size:${size.value}';color:${color.value};`,
          };
        } else {
          return Object.assign(
            _colorObj,
            mixSubTheme(color.value, (_subcolorObj, subcolor) => ({
              [`${color.key}_${subcolor.key}`]: `font-family:${family.value};font-size:${size.value}';color:${subcolor.value};`,
            })),
          );
        }
      }),
    })),
  }));

  console.log(FONT_STYLES);

  const theme = {
    ROOT_SIDE_OFFSET,
    DEVICE_BREAKPOINT,
    COLOR,
    FONT,
    FONT_STYLES,

    MONTSERRAT_SMALL_BLACK: `
        color:${COLOR.BLACK};
        font-size:${FONT.SIZE.MEDIUM};
        font-family:${FONT.FAMILY.MONTSERRAT};
      `,
    MONTSERRAT_MEDIUM_BLACK: `
        color:${COLOR.BLACK};
        font-size:${FONT.SIZE.MEDIUM};
        font-family:${FONT.FAMILY.MONTSERRAT};
      `,
    MONTSERRAT_LARGE_BLACK: `
        color:${COLOR.BLACK};
        font-size:${FONT.SIZE.MEDIUM};
        font-family:${FONT.FAMILY.MONTSERRAT};
      `,
    headerAttr: `
        position: absolute;
        top: 30px;
        font-size: 25px;
        line-height: 35px;
        z-index: 10;
        cursor: pointer;
      `,
    layoutAttr: `
      padding: 150px 0 0 0;
    `,
    minWidth: "320px",
    rootMaxWidth: `calc(100vw - ${ROOT_SIDE_OFFSET} * 2)`,
  };
  return theme;
};
export default Theme();

```