``` 
  public static void hotfix(ClassLoader classLoader, String path) {
        Class clz = null;
        Field pathListFiled = null;
        for (clz = classLoader.getClass(); classLoader != null; clz = clz.getSuperclass()) {
            try {
                pathListFiled = clz.getDeclaredField("pathList");
                if (pathListFiled != null) {
                    pathListFiled.setAccessible(true);
                    break;
                }

            } catch (NoSuchFieldException e) {
                e.printStackTrace();
            }
        }

        //从dexPathList中找到makePathElements
        try {
            Object pathList = pathListFiled.get(classLoader);
            Class pathListClz = pathList.getClass();

            Method makePathElementsMethod = pathListClz.getDeclaredMethod("makePathElements", List.class, File.class, List.class);
            makePathElementsMethod.setAccessible(true);

            //要插入文件的集合
            List<File> list = new ArrayList<>();
            list.add(new File(path));

            ArrayList<IOException> ioExceptions = new ArrayList<>();

            //Element[]
            Object[] pathElements = (Object[]) makePathElementsMethod.invoke(pathList,list, new File(""), ioExceptions);

            //获得pathList中dex数组
            Field dexElementsField = pathListClz.getDeclaredField("dexElements");
            dexElementsField.setAccessible(true);
            Object dexElements[] = (Object[]) dexElementsField.get(pathList);

            //合并数组 pathElements + dexElements
            Object[] newElements = (Object[]) Array.newInstance(pathElements.getClass().getComponentType(),
                    pathElements.length + dexElements.length);

            System.arraycopy(pathElements,0,newElements, 0, pathElements.length);
            System.arraycopy(dexElements,0,newElements, pathElements.length, dexElements.length);

            //反射修改DexPathList中的dexElement值
            dexElementsField.set(pathList, newElements);
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        } catch (NoSuchMethodException e) {
            e.printStackTrace();
        } catch (NoSuchFieldException e) {
            e.printStackTrace();
        } catch (InvocationTargetException e) {
            e.printStackTrace();
        }

    }
```