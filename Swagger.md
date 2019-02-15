@Configuration
@ConditionalOnProperty(name = "swagger.enabled", havingValue = "true")
public class SwaggerConfig {

    @Bean
    public Docket api() {
        return new Docket(DocumentationType.SWAGGER_2)
                .select()
                .apis(RequestHandlerSelectors.any())
                .paths(PathSelectors.any())
                .build()
                .apiInfo(new ApiInfo(
                        "Field Flex File Handling Services",
                        null,
                        null,
                        null,
                        new Contact("vn501wo", null, "salman.baig@walmart.com"),
                        null,
                        null,
                        Collections.emptyList()));
    }

}